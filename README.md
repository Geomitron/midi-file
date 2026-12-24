# midi-file

Use midi-file to parse MIDI files into events and write them back to a file. Install the library with `yarn add @geomitron/midi-file` or `npm install @geomitron/midi-file`.

The parser is loosely based on [midi-file-parser](https://github.com/NHQ/midi-file-parser) and [jasmid](https://github.com/gasman/jasmid). It’s a complete rewrite that uses arrays instead of strings for portability.

## Typescript Usage

```Typescript
import * as fs from 'fs';
import * as midiManager from '@geomitron/midi-file';

// Read MIDI file into a buffer
const input = fs.readFileSync('star_wars.mid');

// Convert buffer to midi object
const parsed = midiManager.parseMidi(input);

// Convert object to midi buffer
const output = midiManager.writeMidi(parsed);

// Write into file
const outputBuffer = Buffer.from(output);
fs.writeFileSync('copy_star_wars.mid', outputBuffer);
```

## Raw Javascript Usage

```js
var fs = require('fs')
var parseMidi = require('@geomitron/midi-file').parseMidi
var writeMidi = require('@geomitron/midi-file').writeMidi

// Read MIDI file into a buffer
var input = fs.readFileSync('star_wars.mid')

// Parse it into an intermediate representation
// This will take any array-like object.  It just needs to support .length, .slice, and the [] indexed element getter.
// Buffers do that, so do native JS arrays, typed arrays, etc.
var parsed = parseMidi(input)

// Turn the intermediate representation back into raw bytes
var output = writeMidi(parsed)

// Note that the output is simply an array of byte values.  writeFileSync wants a buffer, so this will convert accordingly.
// Using native Javascript arrays makes the code portable to the browser or non-node environments
var outputBuffer = Buffer.from(output)

// Write to a new MIDI file.  it should match the original
fs.writeFileSync('copy_star_wars.mid', outputBuffer)
```

The parsed object contains a 'header' and 'tracks'. Each track is an array of events.

## Explicit Formatting

MIDI allows several ways to encode the same event. By default, `writeMidi` uses each event’s formatting flags to reproduce the file you read with `parseMidi` exactly.

To override those flags for the whole file, pass options to `writeMidi`. This is useful when you generate events yourself.
In this example, `writeMidi` uses 0x09 instead of the usual 0x08 for noteOff messages with zero velocity. It also uses running status bytes to compress consecutive events when possible.

```js
var output = writeMidi(parsed, { useByte9ForNoteOff: true, running: true })
```

When you parse a file with `parseMidi`, each event compressed with running status bytes has the `running` flag set.
Each `noteOff` event encoded with 0x09 has the `byte9` property set.

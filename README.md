# timecode

A value class for SMPTE timecode in Ruby. It stores a frame count and a framerate, and does the parsing, formatting and arithmetic for you - drop-frame included.

## Installation

```shell
bundle add timecode
```

## Usage

```ruby
require "timecode"

tc = Timecode.parse("00:00:10:12", 25)
tc.total      #=> 262
tc.to_s       #=> "00:00:10:12"
tc.to_seconds #=> 10.48

(tc + 13).to_s #=> "00:00:11:00"
(tc + Timecode.parse("01:00:00:00", 25)).to_s #=> "01:00:10:12"
```

The framerate defaults to 25 fps. Timecodes are immutable and comparable, so they can be sorted and used in ranges. Combining timecodes with different framerates raises `Timecode::WrongFramerate`.

### Creating timecodes

```ruby
Timecode.new(262, 25).to_s             #=> "00:00:10:12"
Timecode.at(1, 20, 30, 5, 25).to_s     #=> "01:20:30:05"
Timecode.from_seconds(10.48, 25).to_s  #=> "00:00:10:12"
Timecode.parse("1h 20m 30s 5f", 25).to_s #=> "01:20:30:05"
Timecode.parse("00:00:10.48", 25).to_s #=> "00:00:10:12"
Timecode.from_filename_in_sequence("shot_000262.dpx", 25).to_s #=> "00:00:10:12"
```

`Timecode.parse` raises `Timecode::CannotParse` if it can't make sense of the input. `Timecode.soft_parse` returns a zero timecode instead.

### Drop-frame

Use a semicolon before the frames, or pass `true` as the drop-frame flag:

```ruby
tc = Timecode.parse("00:00:10;12", 29.97)
tc.drop? #=> true

plus_ten = tc + Timecode.parse("10:00:00;00", 29.97)
plus_ten.to_s #=> "10:00:10;12"

Timecode.new(1800, 29.97, true).to_s #=> "00:01:00;02"
```

Drop-frame and non-drop-frame timecodes can't be combined, doing so raises `Timecode::WrongDropFlag`.

### Timecode is not wall-clock time

Non-drop-frame timecode counts frames. At 23.976 fps there are 24 frames in every timecode second, so an hour of timecode takes slightly longer than an hour to play:

```ruby
Timecode.parse("01:00:00:00", 23.976).total               #=> 86400
Timecode.parse("01:00:00:00", 23.976).to_seconds.round(1) #=> 3603.6
Timecode.from_seconds(3600, 23.976).to_s                  #=> "00:59:56:10"
```

Use `Timecode.from_seconds` and `Timecode#to_seconds` to convert to and from actual time.

### Framerates

23.976, 24, 25, 29.97, 30, 50, 59.94 and 60 fps are supported. Other framerates have to be permitted first:

```ruby
Timecode.add_custom_framerate!(48)
Timecode.new(96, 48).to_s #=> "00:00:02:00"
```

`Timecode#convert` keeps the frame count and changes the framerate:

```ruby
Timecode.parse("00:00:10:00", 25).convert(24).to_s #=> "00:00:10:10"
```

### Output for other tools

```ruby
tc = Timecode.parse("00:00:10:24", 25)
tc.with_fractional_seconds #=> "00:00:10.96" (FFmpeg)
tc.with_srt_fraction       #=> "00:00:10,96"
tc.to_uint                 #=> 4132 (bit-packed, for DPX and SGI)
```

## License

MIT

Copyright (c) 2008-2027 Julik Tarkhanov

Permission is hereby granted, free of charge, to any person obtaining
a copy of this software and associated documentation files (the
'Software'), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED 'AS IS', WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY
CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,
TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

# Changelog

## 2.2.4 - 2027-01-01

* Point the homepage at GitHub, since guerilla-di.org is no longer available
* Rewrite the README in Markdown, and fix its drop-frame example
* Replace `History.txt` with this changelog, and correct the release dates
* Run the specs with Minitest 5.15+ and Rake 13 (Gwenaël Hagenmuller)

## 2.2.3 - 2024-05-16

* Fix parsing of drop-frame timecodes at every 10th minute (Julien Pervillé)

## 2.2.2 - 2017-06-04

* Replace jeweler with standard rubygems tasks for rolling releases etc.

## 2.2.1 - 2016-06-06

* Add support for drop-frame timecode with proper calculations (pcipriano)

## 2.1.0 - 2015-10-21

* Only accept standard framerates. Use `Timecode.add_custom_framerate!` to permit others.
* `Timecode#to_s` no longer uses the plus sign for 24 fps timecode. `Timecode#inspect` still does.
* Allow hour counts larger than 99. Note that when printed using `to_s` the hours will roll over, use `to_s_without_rollover` to prevent that.
* Improve fractional framerate handling (Philipp Grosselfinger)
* Add `Timecode.from_filename_in_sequence`
* Add `Timecode#with_srt_fraction`, and parse fractional seconds separated with a comma

## 1.1.2 - 2011-11-10

* Fix warnings on Ruby 1.9.3

## 1.1.1 - 2011-06-14

* Fix parsing of tick frame counts in Ruby 1.9 due to `Array#to_s` having different semantics
* Switch to bacon for specs

## 1.1.0 - 2011-05-15

* Add timecode with ticks support, used by CineCanvas (wolfgangw)

## 1.0.0 - 2011-02-16

* After all these years we consider Timecode stable

## 0.3.0 - 2010-10-26

* Let `Timecode.parse` and `Timecode#to_s` handle 24 fps timecode with a plus sign (`00:00:00+10`)

## 0.2.1 - 2010-05-11

* Add `Timecode#coerce` and `Timecode#adjacent_to?`

## 0.2.0 - 2009-02-26

* Properly handle integers starting with 0 in `Timecode.parse` (zef)

## 0.1.9 - 2009-02-23

* Do not be biased when rounding out frames on `from_seconds`

## 0.1.8 - 2009-02-04

* Bail out with empty or whitespace strings passed to `Timecode.parse`
* Add `Timecode#to_seconds` that returns a float value (useful for QuickTime)
* Move the validation routine into the class itself

## 0.1.7 - 2009-01-31

* Simplify parsing code, add more safeguards and remove needless exceptions

## 0.1.6 - 2009-01-28

* Fix RDoc linkage
* Custom Timecode descendants should hold on to their class

## 0.1.5 - 2009-01-18

* Remake tests using test/spec

## 0.1.4 - 2009-01-01

* Expand test coverage
* Some formatting/doc improvements

## 0.1.3 - 2008-12-29

* Implement the format FFmpeg uses (fractional seconds instead of frames)

## 0.1.2 - 2008-12-25

* Fix `to_uint`
* Always use float frame rates and rely on a small delta for comparison

## 0.1.1 - 2008-12-19

* Allow passing framerate to `from_uint`

## 0.1.0 - 2008-12-15

* Birthday!

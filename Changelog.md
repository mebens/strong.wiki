## 1.0.2 - May 10, 2011

**Summary**: Added three new methods. `center` was a complement to `ljust` and `rjust`. The others were from Rails' extensions to Ruby's String class.

**Added**

* The `center` method.
* The `camelize` method.
* The `underscore` method.

## 1.0.1 - May 4, 2011

**Summary**: Nothing has changed in the API, but the implementation of a few things is better.

**Changed**

* A much better implementation of `squeeze`, thanks to [kikito](http://github.com/kikito).
* Changed uses of `string.len` (in the form of `s:len` of course) to `#s`, making things cleaner.
* Improved the implementation of `lstrip`/`rstrip` by using the "%s" pattern.

## 1.0 - April 28, 2011

Initial release.
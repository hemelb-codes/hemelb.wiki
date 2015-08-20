<!-- Name: UnitTests -->
<!-- Version: 1 -->
<!-- Author: hywel -->
# Unit Tests

_**Note:** `Code/build/unitTests` does not exist. Use `unittests_hemelb`._

Unit tests provide a means to define the expected functionality of a unit of code in isolation. These tests allow us to isolate where bugs occur quickly, so writing new tests for untested parts of the code is extremely helpful and wins you Heme-Karma.

HemeLB's unit tests are in the hemelb::unittests namespace and can be run from the /Code/build/unitTests executable. In order to build this, you'll need to install cppunit. On Ubuntu, you should be able to do this with "apt-get install libcppunit-1.12-1 libcppunit-dev".
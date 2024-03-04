## Introduction

Livefetcher relies on tests to sanity check connectors, and the testing is set up to be robust enough that a connector can be merged as long as it passes tests, without actually running it.

This is useful, as to run tests, there are no dependencies on external softwares like postgres, mecab, gow, only some other go modules from go.mod. This makes connector development simpler.

## Testing a single connector

Most of the time, you will only want to test a single connector. Once you have created the connector, added it to the connectors map, and added the test html file (see Connector Development section), you can test the connector using *the key you gave it in the connectors map*.

To do so, simply run `make testconnector c={connectorkey}`, where `{connectorkey}` is the key the connector was given in the connectors map.

That's it! Once the tests pass you can submit a pull request.

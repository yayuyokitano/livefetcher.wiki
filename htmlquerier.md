## Introduction

The htmlquerier package and its Querier struct is the most important part of livefetcher.
Querier is what tells the core where the element containing a specific piece of information is located, and what transformations to apply to the text in that element to get the correct information.

The Querier follows a relatively simple flow with a couple of moving parts you should be aware of.

## Selectors

livefetcher uses xpath selectors. htmlquerier is no exception to this.

## Part 1: Initialization

Initialization is done using either htmlquerier.Q(selector) or htmlquerier.QAll(selector), and will create a Querier struct using that selector as base. It will find the element with that selector, and get the text content of it for further use.

The difference between Q() and QAll() is that Q() only gets the text content of the first matched element, while QAll() creates a slice from the text content of every matched element. This will be explained further in part 2.

## Part 2: Splitter

A Querier may optionally specify a splitter using Querier.SetSplitter(). A splitter will apply some function to the fetched text content, and create a slice of strings from it in some way specified by the splitter function.

Note that a Querier may only have one splitter.

If QAll() is used to initialize the Querier, QAll() counts as the splitter for that htmlquerier, and behavior of the Querier will match the behavior of a Querier that has had a splitter applied to it already.

## Part 3: Filters

A Querier may optionally specify a set of filters to apply to the string or the slice of strings.

For a Querier initialized using Q()

1. First, any filters applied before a splitter (if any) is applied, will be run on the entire initial matched string, with each subsequent filter being run on the result from the previous filters.
2. A splitter function will be applied if specified.
3. Any filters applied after the splitter function will be applied. These will apply individually on every single string in the slice resulting from the splitter. Similar to pre-splitter filters, each subsequent filter will be run on the result of previous filters.

For a Querier initialized using QAll(), step 1 and 2 are skipped, and filters are directly applied to the result of each of the matches from QAll()

The order of filters and splitters is determined based on the order they are chained in the connector declaration.
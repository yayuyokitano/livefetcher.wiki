## Introduction

The htmlquerier package and its Querier struct is the most important part of livefetcher.
Querier is what tells the core where the element containing a specific piece of information is located, and what transformations to apply to the text in that element to get the correct information.

The Querier follows a relatively simple flow with a couple of moving parts you should be aware of.

## Selectors

livefetcher uses xpath selectors. htmlquerier is no exception to this.

## Part 1: Initialization

Initialization is done using either htmlquerier.Q(selector) or htmlquerier.QAll(selector), and will create a Querier struct using that selector as base. It will find the element with that selector, and get the text content of it for further use.

The difference between Q() and QAll() is that Q() only gets the text content of the first matched element, creating a slice with one element; the innerText of the first matched element. On the other hand, QAll() creates a slice from the text content of every matched element.

## Part 2: Filters

A Querier may optionally specify a set of filters to apply to the slice of strings.

Broadly speaking, filters are split into three groups.

1. Simple filters made using AddFilter(). These use function `func(string) string` run on every element in the slice, modifying each string in isolation, without any ability to add or remove elements, and without any ability to use context of other elements in the slice. Most filters are simple filters.
2. Splitters are made using AddSplitter(). These use function `func(string) []string` run on every element in the slice, modifying each string in isolation without context, but with ability to turn one string into multiple strings, adding elements to the slice. Typically these are used to split artist list by some sort of delimiter, but there are more uses.
3. Complex filters are made using AddComplexFilter(). These use function `func([]string) []string` and gives complete control to do anything to the slice. Make sure not to return empty slice, as this will cause errors. If you want to return nothing, return `[]string{""}`
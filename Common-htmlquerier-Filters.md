## Introduction

htmlquerier package ships with several filters meant to make your life easier making a new connector.

This page contains an introduction to some common filters (and splitters), what they do, and some real world examples.

### Before() and After()

These filters do very similar things, and are extremely useful for stripping out undesired info from our string. This is used for date parsing in virtually every connector.

**If match is not found, string is left unchanged!**

Take example from shimokitazawa reg fetcher:

```go
MonthQuerier:     *htmlquerier.Q("//h2").After("年").Before("月")
```
- First selector `//h2` is fetched, which might yield for instance `2024年03月イベントスケジュール`.
- Then only whatever comes after first instance of `年` is kept, leaving `03月イベントスケジュール`.
- Finally, everything before the first instance of `月` is kept, leaving `03`, our correct month number.

### ReplaceAll() and ReplaceAllRegex()

Once again these are pretty self-explanatory, with ReplaceAll doing a simple string substitution and ReplaceAllRegex using regex. ReplaceAllRegex is also frequently used for normalizing whitespace.

Take example from shimokitazawa era fetcher:

```go
TitleQuerier:   *htmlquerier.Q("//h4").ReplaceAllRegex(`\s+`, " ")
```
- First selector `//h4` is fetched, which might yield for instance `A Day in The\nスタジオライブ`.
- Then all whitespace series are replaced with a simple space, leaving us with `A Day in The スタジオライブ`.

### Trim(), TrimPrefix(), and TrimSuffix()

Once again these are fairly self-explanatory. Trim() trims any whitespace from both sides, while TrimPrefix and TrimSuffix removes a given prefix or suffix.

Take example from shimokitazawa artist fetcher:

`ArtistsQuerier: *htmlquerier.Q("//p[contains(@class, 'guestname')]/text()[last()]").Split("\u00A0").Before("』〜").TrimPrefix("『")`

For now we will not worry about the first part of this up until and including the Split. After Split, we may be left with something like `『jikkatsu_c:side』〜 two-man_live 〜`
- `.Before("』〜")` removes the ending part, leaving `『jikkatsu_c:side`.
- `.TrimPrefix("『")` removes the leading character, leaving `jikkatsu_c:side`.

### Split() and SplitRegex()

Split and SplitRegex are the most basic splitters, and takes a string or regex separator that it splits by.

Take example from shimokitazawa live holic fetcher:

`ArtistsQuerier:      *htmlquerier.Q("//p[@class='detail'][1]").Split(" / ")`
- First selector `//p[@class='detail'][1]` is fetched, which might yield for instance `reco / Yanh!!! / LONSTUPID / プルスタンス / SHiROPiA`.
- Then, string is split into slice by ` / `, leaving a slice `[]string{"reco", "Yanh!!!", "LONSTUPID", "プルスタンス", "SHiROPiA"}`

### SplitIgnoreWithin()

SplitIgnoreWithin is the big brother of Split/SplitRegex, for when Split can't handle the job. QAll(), Split(), SplitRegex(), and SplitIgnoreWithin() should together handle basically any case.

First of all, SplitIgnoreWithin uses regex, similar to SplitRegex.

The difference between SplitRegex and SplitIgnoreWithin is that SplitIgnoreWithin takes two additional arguments, left and right runes, which denote left and right delimiters that splitting should not occur within.

Typically, this often ends up used when the split is done on the slash character, because live houses often will put additional information in parentheses that may include slashes we do not want to split by.

Take example from shinsaibashi bronze fetcher:

`ArtistsQuerier:       *htmlquerier.Q("//p[@class='bandlist']").SplitIgnoreWithin(`\n|( \/ )`, '(', ')')`
- First selector `//p[@class='bandlist']` is fetched, which might yield for instance `Day tripper / さよならポエジー / TETORA (info / note)`.
- Then, SplitIgnoreWithin will split the artists but NOT split whats within the parentheses even though it matches, leaving a string slice `[]string{"Day tripper", "さよならポエジー", "TETORA (info / note)"}`
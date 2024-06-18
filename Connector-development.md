## Introduction

Connectors are the components developed for a particular live house website to talk to the core. They set up the metadata, selectors, and queriers that analyzes the webpage, and extracts the relevant data to save lives.

Connectors are written to be relatively basic and declarative, so even without any knowledge of Go you should be able to pick it up and create a connector.

## Creating a new connector

To create a new connector, a few actions must be taken.

First, an implementation for the connector must be written (see below.) This should be added in internal/connectors/{prefecture}.go, under the correct area within the file.

Second, connector implementation must be added to the Connectors map in internal/core/connectors/connectors.go with a unique ID.

Third, a saved html page of a schedule page for the live house must be added in the test folder under the correct subdirectory for the prefecture and area, with the filename being the VenueID property in the connector. This html file will be used to compare against the properties in TestInfo.

Finally, the name of the live house must be added to the two toml files in internal/i18n/locales, one for display on english language site and one for use on japanese language site.
 
## Impementation

First of all, here is an example of a relatively basic connector implementation:

```go
var ShimokitazawaMosaicFetcher = fetchers.Simple{
	BaseURL:        "http://mu-seum.co.jp",
	InitialURL:     "http://mu-seum.co.jp/schedule.html",
	NextSelector:   "//span[contains(@class, 'calendar_next')]/a",
	LiveSelector:   "//table[contains(@class, 'listCal')]",
	TitleQuerier:   *htmlquerier.Q("//tr[1]/td/p[1]"),
	ArtistsQuerier: *htmlquerier.Q("//td[contains(@class, 'live_menu')]/strong").SplitIgnoreWithin(" / ", '（', '）'),
	PriceQuerier:   *htmlquerier.Q("//td[contains(@class, 'live_menu')]/text()[5]"),

	TimeHandler: fetchers.TimeHandler{
		YearQuerier:      *htmlquerier.Q("//td[contains(@class, 'month_eng')]/text()[1]"),
		MonthQuerier:     *htmlquerier.Q("//tr[1]/th").Before("/"),
		DayQuerier:       *htmlquerier.Q("//tr[1]/th").After("/"),
		OpenTimeQuerier:  *htmlquerier.Q("//td[contains(@class, 'live_menu')]/text()[4]").After("OPEN "),
		StartTimeQuerier: *htmlquerier.Q("//td[contains(@class, 'live_menu')]/text()[4]").After("START "),

		IsMonthInLive: true,
	},

	PrefectureName: "tokyo",
	AreaName:       "shimokitazawa",
	VenueID:        "shimokitazawa-mosaic",

	TestInfo: fetchers.TestInfo{
		NumberOfLives:         31,
		FirstLiveTitle:        "『MOSAiC iDOL INFINITY - One hundred -』",
		FirstLiveArtists:      []string{"エレクトリックリボン", "月刊PAM", "セカイシティ", "LUNCH KIDS", "AKUMATICA"},
		FirstLivePrice:        "前売 ¥100 / 当日 ¥1,100(+1Drink ¥600)",
		FirstLivePriceEnglish: "Reservation ¥100 / Door ¥1,100(+1Drink ¥600)",
		FirstLiveOpenTime:     time.Date(2023, 6, 1, 18, 0, 0, 0, util.JapanTime),
		FirstLiveStartTime:    time.Date(2023, 6, 1, 18, 15, 0, 0, util.JapanTime),
		FirstLiveURL:          "http://mu-seum.co.jp/schedule.html",
	},
}
```

However, the connector API is extensive enough to allow a lot of flexibility in adding filters etc.

Each of the properties in the fetchers.Simple object is documented, stating what it does.
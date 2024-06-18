## Introduction

Connectors are the components developed for a particular live house website to talk to the core. They set up the metadata, selectors, and queriers that analyzes the webpage, and extracts the relevant data to save lives.

Connectors are written to be relatively basic and declarative, so even without any knowledge of Go you should be able to pick it up and create a connector.

## Creating a new connector

To create a new connector, a few actions must be taken.

First, an implementation for the connector must be written (see below.) This should be added in internal/connectors/{prefecture}.go, under the correct area within the file.

Second, connector implementation must be added to the Connectors map in internal/core/connectors/connectors.go with a unique ID.

Third, a saved html page of a schedule page for the live house must be added in the test folder under the correct subdirectory for the prefecture and area, with the filename being the VenueID property in the connector. This html file will be used to compare against the properties in TestInfo.

Finally, the name of the live house must be added to the two toml files in internal/i18n/locales, one for display on english language site and one for use on japanese language site.
 
## Implementation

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

In general, it works as follows:
LiveSelector will determine what constitutes a live. Each match of this xpath is considered to be a separate live, and each querier will be run on it to attempt to fetch a live.

You can then use combo of InitialURL + NextSelector to have the first URL to fetch and the selector of a next button to use to get the next month. Alternatively you can use ShortYearIterableURL which is a single format string that will start at current year+month (so in June 2024, string `url/year20%d/month%02d` will yield `url/year2024/month06` first, then it will go to `url/year2024/month07` etc. Both cases will stop iterating once no lives are returned on a page. If there is only one schedule page, with no iteration, simply specify InitialURL without NextSelector.

You generally want a TimeHandler with YearQuerier, MonthQuerier, DayQuerier, as well as Open/StartTimeQuerier. There are some additional flags for cases where year/month/day may be in the wider page, and not in the live html element itself.

PrefectureName, AreaName, VenueID determine the metadata of the livehouse. Ensure that VenueID is globally unique, and please do not change it without an *extremely* good reason. BaseURL determines the base URL to use for links. Ideally you want a separate TitleQuerier, ArtistsQuerier, and PriceQuerier. However, in some cases you can use DetailQuerier to substitute some of these if there is no reliable way to separate them.

Finally, TestInfo is necessary, but should be fairly self-explanatory. Tests in livefetcher will both fetch current URL to check whether any live is returned (not checking content itself), and then also use the live saved to the tests folder to check content of first live against the number of lives and the first live specified in TestInfo.
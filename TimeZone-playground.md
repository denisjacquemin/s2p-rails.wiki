reference: [https://robots.thoughtbot.com/its-about-time-zones](https://robots.thoughtbot.com/its-about-time-zones)

## To check for the current set time zone, in console:

> Time.zone

## Set permanently time zone by setting a config option in config/application.rb

> config.time_zone = "Brussels"

## Set default local in config/application.rb

> config.i18n.default_locale = :fr

## Test local timezone

> I18n.l(Time.now.to_datetime().in_time_zone, format: :short)

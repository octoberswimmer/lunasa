[![Run Apex Tests](https://github.com/octoberswimmer/lunasa/actions/workflows/tests.yml/badge.svg)](https://github.com/octoberswimmer/lunasa/actions/workflows/tests.yml)

# Lunasa
## Drag-and-Drop Account Appointment Scheduler for Salesforce

Schedule events for any account all on one screen. Drag and drop scheduler lets
you plan your day, week, and month, all on one page. Manage your calendar and
make appointments quickly and easily with Lunasa.

![Display accounts filtered by any data field alongside your calendar on one screen](docs/images/Lunasa-App-Exchange-slide2-v2.jpg)

![Drag and drop strategic scheduling blocks for your sales nurturing activities](docs/images/Lunasa-App-Exchange-slide3-v2.jpg)

![Get a holistic view of your account nurturing activities over the week or month](docs/images/Lunasa-App-Exchange-slide4-v2.jpg)

![Label each scheduled item and include notes](docs/images/Lunasa-App-Exchange-slide5-v2.jpg)

![Admins can configure sorting filters to make your sales team more efficient](docs/images/Lunasa-App-Exchange-slide6-v2.jpg)

![Lunasa key benefits](docs/images/Lunasa-App-Exchange-slide7-v2.jpg)

## Installation

[Install Lunasa managed package in production org](https://installer.octoberswimmer.com/?namespace=oscal&version=1.22&id=033f4000000IjDwAAK)

[Install Lunasa managed package in sandbox](https://installer.octoberswimmer.com/?namespace=oscal&version=1.22&id=033f4000000IjDwAAK&endpoint=https://test.salesforce.com)

## Configuration

Review the [brief configuration guide](docs/Lunasa-Drag-and-Drop-Calendar.pdf)
for customization options.

## Tests

The Apex tests run with [aer](https://github.com/octoberswimmer/aer-dist):

```
aer test src
```

The tests of the scheduler page are in `uitest/vane`. They are written in
Vane and run in Chrome by `aer uitest`, which needs `aer` 1.9.0 or later.
`uitest` also has the two Account list views the tests select and the
permission set `Scheduler_Test_User`, which each test assigns to its user:
the Account Scheduler tab, the `Calendar` page and its controller, and the
`Type` field of Event, which the page reads and no profile of a new org can
read. An org has one permission on `Type` for Event and Task, so the
permission set lists both: deployed a second time with `Event.Type` alone,
it lost the permission. The page loads the application from the `Calendar`
static resource, so build it first:

```
yarn build
aer uitest src uitest --parallel 4
```

Each test runs against an org that `aer` starts from `src` and `uitest`
for that test, and creates its own accounts and events. No Salesforce org
is needed.

The same tests run against a sandbox or scratch org that has `src` and
`uitest` deployed. `--account` takes a login of the `force` or `sf` CLI,
and the tests run one at a time:

```
aer uitest src uitest --account my-scratch-org
```

# License

* Free to use in sandboxes and developer orgs
* [Sponsor](https://github.com/sponsors/octoberswimmer) development at the $150/month or $3,000 one-time level for production use.  Includes unlimited users.

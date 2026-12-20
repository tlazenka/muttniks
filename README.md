# Muttniks

_a few things yoked together by violence_

## Swift package

Includes macOS/iOS/Linux macros, and aims via:

- `StateBlaster`: to help define states and transitions enforced _mostly_ at compile time through witnesses and, in authority modes, move-only `~Copyable`s
- `Do`: to provide do-notation conveniences over `Result`
- `ScopedUserDefaults`: to provide scoping and type conveniences for `UserDefaults`

`swift test`

_or_

`docker compose run --rm swift-tests`

_and_

### Muttniks: a direct manipulation faceted JSON explorer built on SQLite

| Scrub | Filter | Scrubap |
| --- | --- | --- |
| <img width="1206" height="2622" alt="Puzzola-1" src="https://github.com/user-attachments/assets/144f00a7-0f53-4c18-87e4-104b2cce862e" /> | <img width="1206" height="2622" alt="Puzzola-2" src="https://github.com/user-attachments/assets/4584aabb-0b60-4f52-9eb7-f757b2e8cb59" /> | <img width="1206" height="2622" alt="Puzzola-3" src="https://github.com/user-attachments/assets/b936a281-f299-483e-96ec-4abc3efd0400" /> |

First, install [Docker](https://www.docker.com/get-started). Then, build the project with:

`docker compose build -v`

Next, start up the containers with...

Oh! I'm terribly sorry, these instructions run the _other_ [project hosted here](#muttniks-forever-an-open-source-dapp-to-show-you-how-we-built-astro-ledger). Unless you'd like a spare `sbt` image hanging around, you can reclaim the 1-2 GB we've accidentally downloaded by running:

`docker compose down --volumes --rmi all --remove-orphans`

_Then_, the choice is yours, sort of:

#### (macOS >= 26) && (Xcode >= 27)

`cd Demos && brew install mint && mint run xcodegen && open MuttniksDemos.xcodeproj`

#### Linux || macOS

`docker compose run --rm earthquakes-cli "$.properties.mag >= 5"`

There actually is a server component, here, too.

```
docker compose up feed-server -d && \
  until code=$(curl -s -o /dev/null -w '%{http_code}' http://localhost:8080/health); [ "$code" = "200" ]; do echo "Waiting for Swift server... status: $code"; sleep 3; done && \
  open -a Safari http://localhost:8080
```

This allows you to sign in on the iPhone app.

### Muttniks Forever: an open source dapp to show you how we built Astro Ledger 

[The original Muttniks](https://hackernoon.com/muttniks-an-open-source-dapp-to-show-you-how-we-built-astro-ledger-8a063b788d0b) has been upgraded in another direction, from Scala/Play! 2 to 3, and from single-page application to server-side rendered (yes, that is an upgrade, although interestingly Muttniks [initially had SSR support](https://github.com/tlazenka/muttniks/tree/v0.1/app/views) too via Twirl). An upgrade from another perspective came from removing Clojure in favor of a Scala monolith.

Launch the WIP through:

```
docker compose up app -d && \
  until code=$(curl -s -o /dev/null -w '%{http_code}' http://localhost:9000/health); [ "$code" = "200" ]; do echo "Waiting for Play\!... status: $code"; sleep 3; done && \
  open -a Safari http://localhost:9000
```

This waits until an OK response from the Play health endpoint and then opens home through Safari. Please note you'll need a browser with wallet support beyond this.


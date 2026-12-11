# UpcomingMovies

A UIKit app that lists upcoming films from The Movie Database (TMDB): a paged list, infinite scroll, title search, and a detail screen.

Swift 4.2 · UIKit · iOS 12 · Kingfisher via CocoaPods · 2020

## The problem

This screen has to be in exactly one of several states at any moment: first load, loading another page, loaded, searching, nothing found, first-page error, next-page error. Those states come from a paged API, where the failure of page 4 is not the failure of page 1 and should not wipe the list you already have. The usual result - a few `isLoading` / `hasError` booleans on the view controller - is where screens like this rot: two flags end up true at once and the spinner sits on top of an error message.

## What I chose and why

**One enum instead of flags.** `UpcomingMoviesViewState` is `loading`, `loadingMore`, `finished`, `filtering`, `empty(message)`, `error(ApiError)`, `errorLoadingMore`. The view controller's `state` property is the only thing the screen renders from (`screen.changeUI(for:)`), so impossible combinations stop existing and "the next page failed" is its own case.

**A coordinator for navigation.** `AppCoordinator` owns the navigation controller and starts `UpcomingMoviesCoordinator`; the list screen talks to `UpcomingMoviesCoordinatorDelegate` to push the detail screen. Navigation is not the list screen's business, and the screen can be created with a stub coordinator.

**An API layer split by concern.** `Endpoints` builds URLs, `Params` and `Headers` are plain types, `Request.get<T: Decodable>` owns the URLSession call and turns non-2xx bodies into `ApiError`, and each feature has a small service behind a protocol (`MovieService` / `MovieApi`, `GenreService` / `GenreApi`). The view controller is initialised with those services as parameters, so fakes can replace them without touching the network.

**The data source owns infinite scroll.** `UpcomingMoviesDataSource` is a separate `UITableViewDataSource` that calls a delegate when it renders the second-to-last row. The view controller decides whether paging is allowed (`canInfiniteScroll`: not filtering, fewer movies loaded than `total`, state is `finished` or `errorLoadingMore`). Hitting the bottom during a search, or after the last page, does nothing.

**Empty and error are real views.** `UpcomingMoviesEmptyView` and `UpcomingMoviesErrorView` are separate views, and the error view has a retry button wired back through `UpcomingMoviesErrorViewDelegate`.

## What failed, and what I did about it

**The state enum's equality is wrong, and I know it.** `UpcomingMoviesViewState` has a hand-written `==` that compares only the case name, so `.empty("No movies found") == .empty("Inception")` and two different `.error` values compare equal. The screen only redraws when `state` changes, so a second, different empty message or error can leave the old text on screen. The fix is to compare the payloads, or to delete the custom `==` and let Swift synthesise `Equatable`. This is the first thing I would change.

**The API key is committed in source.** `Constants/MovieApiConfig.swift` holds the TMDB key. It belongs in an `.xcconfig` that is not in the repository, and the key committed here has been public since 2020 and should be treated as burned and replaced.

**Pods and `.DS_Store` are committed.** `Pods/` should be resolved from `Podfile.lock` with `Pods/` ignored, and `.DS_Store` should never have been tracked.

## How I know it works

Honestly: it has no tests. What exists is the app running against the live TMDB API and five screenshots in `screenshots/`. The first tests, if I picked this up again, would cover the parts that are pure logic and easy to get wrong: `canInfiniteScroll` (five conditions), the title filter, and the page bookkeeping in `getMovies(page:)`.

## Running it

```
pod install
open UpcomingMovies.xcworkspace
```

The app needs a TMDB API key in `Constants/MovieApiConfig.swift`.

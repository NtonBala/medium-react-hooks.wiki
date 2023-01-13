## General
1. <strike>To deploy CRA to [GitHub Pages](https://create-react-app.dev/docs/deployment/#github-pages) `package['homepage']` should be specified. This causes project is opened on `/:projectname` path instead of `/`. Add quick fix to Routes:</strike>
```
  {/* TODO: Remove when another decision for package['homepage'] is found */}
  {process.env.NODE_ENV === 'development' && (
    <Route path={process.env.PUBLIC_URL}>
      <Redirect to="/" />
    </Route>
  )}
```
2. Find appropriate fix for `package['homepage']` issue (paragraph 1).
3. <strike>Remove verbose app wrapper from `src/index.js`.</strike>
4. <strike>Add [`404`](https://v5.reactrouter.com/web/example/no-match) page.</strike>
5. Add Error Boundaries.
6. Choose git flow and set repo settings.
7. <strike>Fix `NoMatch` page localization issue.</strike>
8. On `Authentication` page substitute `isSuccessfulSubmit` with `isLoggedIn` from `CurrentUserContext`.
9. In case of request error set `currentUser.isLoading: false` on authentication and App mounting.
10. Implement [private routing](https://devsday.ru/blog/details/62270) (`/login`, `/register` pages are avilable in logged in state, as `/articles/:slug` & `/profiles` are available in logged out state).
11. Format article date according to [conduit](https://demo.productionready.io/) demo.
12. Add validations to `range` utility.
13. Install tests.
14. Write tests for `range` utility.
15. Write tests for `getPaginator` utility.
16. Add validations to `getPaginator` utility.
17. Refactor `Loading` to support local & global loader.
18. Update reusable components to support Reusable Components demands.
19. Fix `Loading...` css for feed in `GlobalFeed`.
20. Fix `FeedToggler`'s Your Feed when not logged in.
21. Extract `Banner` component from `GlobalFeed` into `GlobalFeed/Banner`, show it only for not logged in users.
22. Extract language libraries.
23. Wrap `Loading` & `ErrorMessage` with `articles-preview` class.
24. Remove in `Routes.js` all `exact` except `main`.
25. Add redirect to `YourFeed` for logged in users in `GlobalFeed`.
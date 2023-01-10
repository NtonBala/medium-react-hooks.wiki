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
7. Decompose form components (extract form atoms & molecules).
8. <strike>Fix `NoMatch` page localization issue.</strike>
9. On `Authentication` page substitute `isSuccessfulSubmit` with `isLoggedIn` from `CurrentUserContext`.
10. In case of request error set `currentUser.isLoading: false` on authentication and App mounting.
11. Implement [private routing](https://devsday.ru/blog/details/62270) (`/login`, `/register` pages are avilable in logged in state, as `/articles/:slug` & `/profiles` are available in logged out state).
12. Format article date according to [conduit](https://demo.productionready.io/) demo.
13. Add validations to `range` utility.
14. Install tests.
15. Write tests for `range` utility.
16. Write tests for `getPaginator` utility.
17. Add validations to `getPaginator` utility.
18. Refactor `Loading` to support local/global loader.
19. Update reusable components to support Reusable Components demands.
20. Fix `Loading...` css for feed in `GlobalFeed`.
21. Fix `FeedToggler`'s Your Feed when not logged in.
22. Extract `Banner` component from global and tag feed.
23. Extract language libraries.
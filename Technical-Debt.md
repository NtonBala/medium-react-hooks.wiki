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
8. Decompose form components (extract form atoms & molecules).
9. Fix `NoMatch` page localization issue.
10. On `Authentication` page substitute `isSuccessfulSubmit` with `isLoggedIn` from `CurrentUserContext`.
11. In case of request error set `currentUser.isLoading: false` on authentication and App mounting.

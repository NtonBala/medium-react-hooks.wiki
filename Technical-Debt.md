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
3. Remove `<div className="App">` wrapper from `src/index.js`.
4. Add `404` page.
5. Add Error Boundaries.
6. Choose git flow and set repo settings.
7. Refactor `Authentication` page: create single `onChange` handler (maybe `name` attr mapping?).
8. Substitute HTML built in `email` validation (use regex?).
9. Add custom `password` validation (write regex?).


## General
1. <stroke>To deploy CRA to [GitHub Pages](https://create-react-app.dev/docs/deployment/#github-pages) `package['homepage']` should be specified. This causes project is opened on `/:projectname` path instead of `/`. Add quick fix to Routes:</stroke>
```
  {/* TODO: Remove when another decision for package['homepage'] is found */}
  {process.env.NODE_ENV === 'development' && (
    <Route path="/medium-react-hooks">
      <Redirect to="/" />
    </Route>
  )}
```
2. Remove `<div className="App">` wrapper from `src/index.js`.

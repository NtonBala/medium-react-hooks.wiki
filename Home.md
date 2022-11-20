# medium-react-hooks wiki

## Technical Debt
1. To deploy CRA to [GitHub Pages](https://create-react-app.dev/docs/deployment/#github-pages) `package['homapage']` should be specified. This causes the project is opened on `/:projectPage` path instead of `/`. Substitute quick fix in Routes:
```
  {/* TODO: Remove when another decision for package['homepage'] is found */}
    {process.env.NODE_ENV === 'development' && (
      <Route path="/medium-react-hooks">
        <Redirect to="/" />
      </Route>
    )}
```

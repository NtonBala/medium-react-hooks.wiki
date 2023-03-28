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
8. <strike>On `Authentication` page substitute `isSuccessfulSubmit` with `isLoggedIn` from `CurrentUserContext`.<strike/>
9. In case of request error set `currentUser.isLoading: false` on authentication and App mounting.
10. <strike>Implement [private routing](https://devsday.ru/blog/details/62270): `Authentication` page is available in logged in state, as `YourFeed` are available in logged out state.</strike>
11. <strike>Format article date according to [conduit](https://demo.productionready.io/) demo.</strike>
12. Add validations to `range` utility.
13. Install tests.
14. Write tests for `range` utility.
15. Write tests for `getPaginator` utility.
16. Add validations to `getPaginator` utility.
17. Consider refactoring `Loading` to support local & global loader and extracting it to `useLoading` hook.
18. <strike>Update reusable atoms to support Reusable Components demands.</strike>
19. <strike>Fix loading and error state css in `PopularTags` and `GlobalFeed`.</strike>
20. <strike>Fix `FeedToggler`'s Your Feed when not logged in.</strike>
21. <strike>Extract `Banner` component from `GlobalFeed` into `GlobalFeed/Banner`, show it only for not logged in users.</strike>
22. <strike>Extract language libraries.</strike>
23. <strike>Remove in `Routes.js` all `exact` except `main`.</strike>
24. Investigate app load when token is expired: 
![image](https://user-images.githubusercontent.com/22988178/212570477-c2e0bffa-8428-414e-b91c-af5da8df3007.png)
Fix `user` call.
25. <strike>Extract `Authentication` heading.</strike>
26. <strike>Extract `ArticlePreview` component.</strike>
27. Implement toasts.
28. Extract `AuthenticationForm` component.
29. <strike>Extract article's banner.</strike>
30. <strike>Fix editting not own article (should be fixed by adding proper UI to `Article` page).</strike>
31. Extract feed fetching logic into custom hook.
32. <strike>Fix loading & error state CSS on `TagFeed`, `YourFeed` pages.</strike>
33. Fix when click logout user is redirected but local storage is not cleared.
34. <strike>Fix `TagFeed` banner when logged in: extract `/tags/:slug` and `/` banner to `Components` and add logged in check to `TagFeed`.</strike>
35. <strike>Extract `UserInfo` and `ArticlesToggle` from `UserProfile` page.</strike>
36. <strike>Fix empty tag in tags components.</strike>
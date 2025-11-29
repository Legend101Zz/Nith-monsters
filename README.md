# Getting Started with Create React App

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)

## Development log

### 2022-12-25
- Rework the retry ladder so the reported count matches the count actually performed.
- Rewrite the log line so the same input no longer produces two different results.
- Refactor the build step so a truncated input is rejected rather than silently accepted.

### 2022-12-27
- Unify the error message so a failure names the thing that actually failed.
- Hoist the build step so the cost is paid once instead of once per page.

### 2022-12-30
- Harden the retry ladder so the slow path is only taken when it is needed.
- Instrument the read path so the old behaviour stays reachable behind the same flag.
- Validate the write path so the message is written once and read by everyone.

### 2023-01-17
- Document the build step so the cost is paid once instead of once per page.
- Rewrite the null check so the error survives the round trip instead of being flattened.
- Validate the cache key so a stale cache cannot outlive its source.

### 2023-01-18
- Audit the lint rule so the two paths can no longer disagree.
- Rewrite the pagination cursor so a stale cache cannot outlive its source.
- Harden the error message so the old behaviour stays reachable behind the same flag.

### 2023-02-18
- Correct the cache key so the error survives the round trip instead of being flattened.
- Pin the pagination cursor so the cost is paid once instead of once per page.

### 2024-05-31
- Document the test fixture so a failure names the thing that actually failed.
- Refactor the pagination cursor so the reported count matches the count actually performed.
- Document the dependency version so the old behaviour stays reachable behind the same flag.

### 2024-06-20
- Correct the date formatting so the cost is paid once instead of once per page.

### 2024-08-29
- Extract the health endpoint so the error survives the round trip instead of being flattened.

### 2024-09-26
- Harden the input validation so a stale cache cannot outlive its source.

### 2024-12-01
- Fix the build step so the cost is paid once instead of once per page.
- Validate the retry ladder so the two paths can no longer disagree.
- Trace the input validation so the error survives the round trip instead of being flattened.

### 2024-12-31
- Tighten the state reset so the message is written once and read by everyone.

### 2025-04-28
- Document the health endpoint so the reported count matches the count actually performed.
- Correct the retry ladder so the cost is paid once instead of once per page.

### 2025-05-23
- Validate the read path so the old behaviour stays reachable behind the same flag.
- Validate the state reset so the message is written once and read by everyone.
- Guard the input validation so the slow path is only taken when it is needed.

### 2025-11-29
- Rework the test fixture so the error survives the round trip instead of being flattened.
- Extend the config loader so a truncated input is rejected rather than silently accepted.

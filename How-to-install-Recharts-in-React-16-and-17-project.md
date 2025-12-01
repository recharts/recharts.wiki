If you attempt to use Recharts version 3 in your React 16 project, you will find this error:

```
npm error code ERESOLVE
npm error ERESOLVE could not resolve
npm error
npm error While resolving: react-redux@9.2.0
npm error Found: @types/react@16.14.63
npm error node_modules/@types/react
npm error   dev @types/react@"^16.8.x" from the root project
npm error   peer @types/react@"^16.0.0" from @types/react-dom@16.9.25
npm error   node_modules/@types/react-dom
npm error     dev @types/react-dom@"^16.8.x" from the root project
npm error
npm error Could not resolve dependency:
npm error peerOptional @types/react@"^18.2.25 || ^19" from react-redux@9.2.0
npm error node_modules/react-redux
npm error   peer react-redux@"8.x.x || 9.x.x" from recharts@3.0.0-alpha.9
npm error   node_modules/recharts
npm error     recharts@3 from the root project
npm error   peerOptional react-redux@"^7.2.1 || ^8.1.3 || ^9.0.0" from @reduxjs/toolkit@2.6.1
npm error   node_modules/@reduxjs/toolkit
npm error     peer @reduxjs/toolkit@"1.x.x || 2.x.x" from recharts@3.0.0-alpha.9
npm error     node_modules/recharts
npm error       recharts@3 from the root project
npm error
npm error Conflicting peer dependency: @types/react@19.0.12
npm error node_modules/@types/react
npm error   peerOptional @types/react@"^18.2.25 || ^19" from react-redux@9.2.0
npm error   node_modules/react-redux
npm error     peer react-redux@"8.x.x || 9.x.x" from recharts@3.0.0-alpha.9
npm error     node_modules/recharts
npm error       recharts@3 from the root project
npm error     peerOptional react-redux@"^7.2.1 || ^8.1.3 || ^9.0.0" from @reduxjs/toolkit@2.6.1
npm error     node_modules/@reduxjs/toolkit
npm error       peer @reduxjs/toolkit@"1.x.x || 2.x.x" from recharts@3.0.0-alpha.9
npm error       node_modules/recharts
npm error         recharts@3 from the root project
npm error
npm error Fix the upstream dependency conflict, or retry
npm error this command with --force or --legacy-peer-deps
npm error to accept an incorrect (and potentially broken) dependency resolution.
```

This is because npm doesn't observe dependencies of dependencies when resolving versions.

## Fix for npm

The fix for this is to [give npm a hint using `overrides` in your `package.json` file](https://docs.npmjs.com/cli/v8/configuring-npm/package-json#overrides):

```json
  "overrides": {
    "recharts": {
      "@reduxjs/toolkit": "^1.9.7",
      "react-redux": "^8.1.3",
      "redux": "^4.2.1",
      "react": "^16.8.x",
      "react-dom": "^16.8.x"
    }
  }
```

See example project here: https://github.com/recharts/recharts-integ/blob/main/integrations/ts-react16-overrides/package.json

Also note that the syntax for overrides changed sometime between node v22 and node v24. I found that this flat variant works in both versions so try that if you are running into problems.

## Fix for yarn

If you are [using yarn, you need to provide `resolutions` instead](https://classic.yarnpkg.com/lang/en/docs/selective-version-resolutions/):

```json
  "resolutions": {
    "react": "^16.8.x",
    "react-dom": "^16.8.x"
  }
```

Also see an example project here: https://github.com/recharts/recharts-integ/blob/main/integrations/ts-react16-resolutions/package.json

## npm + yarn

If you are creating a library and want to support both npm and yarn and React 16, you can put both `overrides` and `resolutions` in the same package.json and it will work fine: https://github.com/recharts/recharts-integ/blob/main/libraries/my-charts-react16/package.json

## React 17

Similarly but different with React 17 you will receive 
```
Attempted import error: 'useSyncExternalStore' is not exported from 'react' (imported as 'React').
```

To resolve do similar to the above but for your version of React 17

https://github.com/recharts/recharts-integ/blob/main/integrations/ts4-react17/package.json#L34-L45

## Why do I need to do any of this

- redux-toolkit v1 supports React 16-17
- redux-toolkit v2 supports React 18-19
- Recharts supports React 16 - 19
- So naturally to cover the full range, Recharts also supports redux-toolkit v1+v2

The problem with both npm and yarn is that they will install the most recent peer dependency. There is no smart graph resolution, instead they just fail or install duplicate React versions. So you need to give them both a hint to install the one version behind - which is what the `overrides` and `resolutions` are doing.

One day we will drop React16-17 support in Recharts and this installation problem will go away!
To fix TypeScript errors temporarily, cast "as any" or "as X", or alternatively use
```// @ts-expect-error TODO```

___
tsconfig.json
```
{
  "compilerOptions": {
    "outDir": "lib",
    "sourceMap": true,
    // TODO: re enable
    "noImplicitAny": false,
    "module": "commonjs",
    "lib": [
      "dom",
      "dom.iterable"
    ],
    "downlevelIteration": true,
    "target": "es5",
    "jsx": "react",
    "allowJs": true,
    "allowSyntheticDefaultImports": true,
    "esModuleInterop": true,
    "resolveJsonModule": true,
    "baseUrl": ".",
    "paths": {
      "*": ["resources/js/*"],
      "@test-utils/*": ["resources/js/test-utils/*"]
    }
  },
  // "files": ["./resources/js/home.tsx"]
  "include": [
    "./resources/js/**/*.ts",
    "./resources/js/**/*.tsx",
  ]
}
```
**CSS :**
- BEM (naming convention)
- Main bundle loaded on all pages not injected
- one file per block
- include as a module in the tsx file and inject at runtime ?

**TS :**
- converts tsx and ts (??) files in the same directories
- config (compilerOptions): 
   
``` json
"compilerOptions": {
    "lib": [ 
      "es2015",
      "dom"
    ],
    "noImplicitAny": true,
    "preserveConstEnums": false,
    "removeComments": true,
    "module": "commonjs",
    "target": "es5",
    "jsx": "preserve",
    "skipLibCheck": true
  }
```

**Polyfills:**
- TODO

**Webpack :**
- bundles for the server side all the necessary jsx files containing the components using an entry point server.js into server.bundle.js
- client side bundles for each page (entry points)
- main bundle CSS
- bundle CSS for each component

**React.AspNet :**
- init with the server.bundle.js
- renders on servers side the components entry points


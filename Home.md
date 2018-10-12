----

# Zeron 3 is here and the new docs can be found here

[Zeron3 Docs](https://github.com/attack-monkey/zeron3Docs/wiki)

> Read on for Zeron2 docs

----

Welcome to Zeron, a lightweight functional / reactive application framework for typescript

- Zeron omits any propietry html templating - in favour of pure javaScript ${templating}
- Zeron encourages functional programming over oo to reduce state related complexity
- State is only stored in one place
- State is immutable - so rather than mutating state, any new state is put on top of an 'undo stack'

## Get started

Create your project

```

npm init

```

Install parcel globally to use parcel from the CLI

```

npm i -g parcel

> Zeron uses parcel.js as it's bundler of choice - due to it's simple out of the box power.

```

In your package - add the start script, and build script

```json

"scripts" : {
    "start": "parcel index.html",
    "build": "parcel build index.html --public-url /",
    ...
}

```

Now install Zeron

```

npm i zeron

```

To run Zeron locally ...

```

npm start

```

To build ...

```

npm run build

```

Create an index.html

```html

<html>
    <head>
        <title>My Zeron project</title>
    </head>
    <body>
        <!-- Your application's first component-socket -->
        <div id="entry-socket"></div>
        
        <!-- Call index.ts to boot up your javascript / typescript -->
        <script src="./index.ts"></script> 
    </body>
</html>

```



### Check out the [Docs](https://github.com/attack-monkey/zeron/wiki/Docs)

### Check out the [Seed Project](https://github.com/attack-monkey/zeron-seed)
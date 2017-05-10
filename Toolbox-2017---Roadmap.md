## Drop generated styleguide
To offer a more **flexible**, **durable** and **maintainable** styleguide, we decide to drop the generated styleguide out of the projects. Instead, we are going to use a “styleguide reader” built with React (check the [poc](https://github.com/frontend/toolbox-reader) ). The only thing that every project have to produce is an `index.html` who list all the components and the data inside the `./build` directory. This directory will be used to display our styleguide on a *gh-pages* using the reader’s CDN.

**This new interactive reader will offer all current features**, Twig templating, better components presentation, components autocomplete (remember Cortana) and maybe a lot more in the feature like types & color settings.

## Drop build tasks
Like [react-scripts](https://github.com/facebookincubator/create-react-app/tree/master/packages/react-scripts), all build tasks and processes will become a single project’s *devDependency*.  All those tasks and command will be fire **using npm scripts**. With this approach, it will be easier to update our tasks for existing projects without refactoring everything. 

## Only the essential
Only the essential will remain inside the projects; **styles** (Sass), **scripts** (JS), **components** (Twig) and **documentation**.

## Generator updates
As described earlier, all tasks will be externalized out of the generator’s template. If possible, a new task to update 2016+ projects will be added or, at least, a documented workflow to achieve it. **A more HTTP2/modern file structure will appear** with something like :
```
.
└── assets
    └── components
        ├── atoms
        │   └── button
        │       ├── button.scss
        │       ├── button.twig
        │       ├── button_danger.twig
        │       └── button.yml
        ├── mollecules
        └── ...
```

## Documentation
After a year without any documentation, we will finally create in a dedicated *gh-pages*.
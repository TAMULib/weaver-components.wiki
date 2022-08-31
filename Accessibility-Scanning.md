There are several tools available to perform scanning against accessibility standards, such as:
- [Wave](https://wave.webaim.org/)
- [Google Chrome Lighthouse](https://github.com/GoogleChrome/lighthouse)
- [AXE](https://www.deque.com/axe/)

This guide goes over utilizing the **AXE** tool from a terminal.

## Scanning Weaver Components

The components can be scanned using the **AXE** tool to help meet **WCAG 2.1 AA**.
This requires two terminals to perform.

The first terminal is for starting up the service from within an [[already downloaded or cloned components repository|https://github.com/TAMULib/weaver-components#readme]].
```
npm install
npm run build
npm run start
```

Once the service is successfully running in the first terminal, then in the second terminal perform the following steps.

1. If the **AXE** tool is not already installed, then install it:
```
npm install @axe-core/cli -g
```

2. Run the **AXE** tool against the site with the appropriate tag, such as `wcag21aa` for **WCAG 2.1 AA**.
```
axe http://localhost:4200/ --tags wcag21aa --save weaver-components.json
```

- If `--tags wcag21aa` is not specified, then the default of processing all available rules is performed.
- If `--save weaver-components.json` is not specified, then the `weaver-components.json` file containing the results is not generated.

## References

- https://www.w3.org/WAI/WCAG21/quickref/
- https://www.w3.org/TR/WCAG21/
- https://github.com/dequelabs/axe-core-npm
- https://github.com/dequelabs/axe-core-npm/blob/master/packages/cli/README.md
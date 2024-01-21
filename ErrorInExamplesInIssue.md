

It's important that the example you include in your bug report is complete, doesn't have undefined variables etc. Otherwise it's extra work for us even to reproduce the issue. The linter does close such issues, but will reopen those once the issue fixed. Thanks for the understanding.


Some notes:
1. Code samples have to be enclosed in triple quotes followed by jsx or tsx
    ````
     ```jsx
     import ...
     ```
    ````
   
   or 

    ````
     ```tsx
     import ...
     ```
    ````

2. Do not import 3rd party libraries assets, as our example doesn't have the libraries installed. And the idea that we can copy paste the provided component to our [example app](https://github.com/rnmapbox/maps/blob/main/example/src/examples/BugReportExample.js) and then we can work there.
3. Prefer js to typescript unless you component demonstrates a typescript specific issue.


See also:
* https://stackoverflow.com/help/minimal-reproducible-example
* https://github.com/renovatebot/renovate/blob/main/docs/development/minimal-reproductions.md
* https://gist.github.com/Rich-Harris/88c5fc2ac6dc941b22e7996af05d70ff



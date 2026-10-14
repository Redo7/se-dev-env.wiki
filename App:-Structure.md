Just like StreamElements, se-dev-env works using "overlays" and "widgets".

An overlay, and the widgets created on that overlay are stored inside `/overlays/` inside of the app's root folder. They are regular folders with all the related files inside of them.

```
../se-dev-env/
└── overlays
    └── overlay-name-3629bb81-b3b3-43f3-ae74-6c9c6acfd987
        ├── some-other-widget-name-9e10ee48-b174-4474-87a5-079469733828
        └── widget-name-d846edbd-b571-4fee-a51a-6f8375ff2465
```

The folder (for overlay and widget) names are normalized to be lowercase with all the spaces replaced with `-`, and a UUID attached at the end to avoid conflicts.
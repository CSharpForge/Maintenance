# Maintenance

A static "We'll be back soon" page served by nginx, for showing during planned maintenance.

## Build and run

```bash
docker build -t maintenance .
docker run --rm -p 8080:80 maintenance
```

Then open <http://localhost:8080>.

## Notes

- The image is built for **linux/arm64** (see the `FROM --platform` line in the `Dockerfile`). Change that line to run it on another architecture.
- The page lives in `dist/`. The "Estimated downtime" text is set by hand in `dist/index.html`.

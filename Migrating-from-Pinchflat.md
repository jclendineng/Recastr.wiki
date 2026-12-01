Recastr is a drop-in replacement for Pinchflat and Tubeless - the data format is identical, so no database changes are needed. This works whether you're coming from the original `kieraneglin/pinchflat`, the `ghostmaintainers/pinchflat` fork, or Tubeless.

## Steps

1. Back up your `/config` directory.
2. Stop the old container.
3. Change the image reference in your `docker run` command or compose file:

```text
ghcr.io/kieraneglin/pinchflat:latest       →  ghcr.io/jclendineng/recastr:latest
ghcr.io/ghostmaintainers/pinchflat:latest  →  ghcr.io/jclendineng/recastr:latest
ghcr.io/jclendineng/tubeless:latest        →  ghcr.io/jclendineng/recastr:latest
```

4. Recreate the container. Your `/config` and `/downloads` volumes carry over unchanged, and any pending database migrations run on first boot.

On first startup you'll be asked to accept the terms of use before the UI loads. Indexing and downloads keep running in the background until you do.

> [!WARNING]
> Migration is one-way. Recastr develops independently and won't guarantee forward-compatibility with Pinchflat, so there is no supported path back once you've migrated. Keep your `/config` backup if you want a safety net.

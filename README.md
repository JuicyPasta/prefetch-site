# prefetch-site

What serves [prefetch.ottoapp.dev](https://prefetch.ottoapp.dev/): the pages of Prefetch.

There is no site in here. The pages are written in [juicypasta.github.io](https://github.com/JuicyPasta/juicypasta.github.io) under `prefetch/`, and `mirror.py` copies them to the root of prefetch.ottoapp.dev every hour. To change a page, change it there, then run the mirror if it can't wait:

```sh
gh workflow run mirror.yml -R JuicyPasta/prefetch-site
```

Both hosts serve the same files. prefetch.ottoapp.dev is the pages' canonical address; the old one (`juicypasta.github.io/prefetch/`) keeps working because the app and the store listings link to it. The privacy policy is the one page whose canonical address stays at the old host.

The pages can only use files of their own folder: a stylesheet or image above `prefetch/` (say `../site.css`) isn't in this site, so the mirror stops and publishes nothing until the page is fixed.

```sh
python mirror.py ../juicypasta.github.io out    # the site, as it would be published
python -m pytest -q test_mirror.py
```

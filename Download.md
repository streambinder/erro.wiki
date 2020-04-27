# Download

To download latest version, please, reach latest [GitHub repository](https://github.com/streambinder/resume) release. Otherwise, if you want to grab it from the shell (or in any other way you prefer), you can use (or adapt) the following snippet:

```bash
lang="en"
variant="europass"
release="https://github.com/streambinder/resume/releases/latest"
origin="$(curl -Ls -o /dev/null -w %{url_effective} "${release}")"
curl "${origin/tag/download}/${variant}_${lang}.pdf" -o resume.pdf
```
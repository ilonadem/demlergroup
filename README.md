# demlergroup website

to view the website locally, run:
```
python3 -m http.server 8000
```

sometimes website attributes are cached, so make sure to force reload the website to view all the latest changes by running: ```cmd + shift + r ``` (command might be different on windows, but this works on a mac).

when you change `assets/styles.css`, also bump the version tag on the stylesheet link in every html page (e.g. `styles.css?v=20261220b` → `styles.css?v=20261221`). the live site sits behind cloudflare, which caches `styles.css` for up to 4 hours, so without a new tag the live site can show new html with old styles. a find-and-replace across all the html files does it:
```
grep -rl 'styles.css?v=' --include='*.html' . | xargs sed -i '' 's/styles.css?v=[0-9a-z]*/styles.css?v=NEWDATE/'
```
(replace `NEWDATE` with today's date, e.g. `20261221`.)

# ToDos
- [ ] host paper PDFs on our end 
- [ ] add more content to group varia
- [ ] automate papers on the publications page
- [ ] add group news as it comes up
- [ ] add a group meeting photo to homepage

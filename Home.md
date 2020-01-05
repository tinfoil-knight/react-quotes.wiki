# Fixes:

**Problem:** index.html of create-react-app build not working
**Solution:** create a "homepage" property and add "." in package.json
> Note: There is no need to put the GitHub project url as homepage now.

**Problem:** Loading the unpacked extension in Chrome shows content-security-policy errors that prevent inline js from running.
**Solution:** Move the js between script tags from the index.html file to a external file.

**Problem:** Scraping data from Goodreads
**Solution:** document.querySelectorAll('.quoteText').forEach(el => console.log(el.innerText))


### PADD tells me Pi-hole is out-of-date when it’s not.

**Issue:**
PADD will show that one or all parts of Pi-hole are out-of-date.

**Workaround**
- Exit PADD by hitting `Ctrl+C` twice.
- Delete the piHoleVersion file with:
  `rm piHoleVersion`
- Restart PADD with:
  `./padd.sh`

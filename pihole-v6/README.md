# Lists and rules for Pi-hole 6

| File | What | Where in Pi-hole |
|---|---|---|
| `block-lists.txt` | addresses of the block lists | Lists > paste all > Add blocklist, then Tools > Update Gravity |
| `block-exact.txt` | single names to block | Domains > Domain > Add to denied domains |
| `block-regex.txt` | patterns to block | Domains > RegEx filter > Add to denied domains |
| `allow-exact.txt` | names that must work | Domains > Domain > Add to allowed domains |

- About 3.3 million names together: strict. Something does not work? Look in the Query Log and allow the name.
- `doh.txt` in the block lists stops encrypted DNS that goes around Pi-hole. A phone with a fixed "Private DNS" provider then has no names: set it to Automatic or Off.
- `allow-exact.txt` has only names that are also in the public list [anudeepND/whitelist](https://github.com/anudeepND/whitelist). It allows some advertising and statistics names that websites or apps need: read it before you use it.
- Not every rule here is the best possible one; some patterns overlap.

Image with Pi-hole and its own Unbound: [pihole-unbound-hyperlocal](https://github.com/edino/pihole-unbound-hyperlocal).

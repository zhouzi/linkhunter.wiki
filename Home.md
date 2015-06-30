Please have a look at the [README.md](https://github.com/Zhouzi/LinkHunter/blob/gh-pages/README.md) for a proper introduction to LinkHunter and usage.

# Instantiation

Now that [LinkHunter is included in your page](https://github.com/Zhouzi/LinkHunter#usage), the next step is to create a new instance to you have access to its api.

```javascript
var linkHunter = new LinkHunter();
```

What you are able to do then is documented in [API: LinkHunter](https://github.com/Zhouzi/LinkHunter/wiki/1.-API:-LinkHunter).

---

*Difference between [LinkHunter](https://github.com/Zhouzi/LinkHunter/wiki/1.-API:-LinkHunter) and [Link](https://github.com/Zhouzi/LinkHunter/wiki/2.-API:-Link)...*

"LinkHunter" is the library itself and is what you'll use to deal with links. On the other hand, "Link" is a class that is used by LinkHunter. So everytime it has to deal with a link, it's going to build a new "Link" instance. This class has some special properties and methods which are documented in [API: Link](https://github.com/Zhouzi/LinkHunter/wiki/2.-API:-Link).
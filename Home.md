# LinkHunter

Detect links that real users actually type.

LinkHunter's purpose is to match links that users type as well as the ones they copy/paste.
The difference between the two is that users rarely type urls in the form of `http://twitter.com/` but rather `twitter.com`.
It means that LinkHunter is able to match:

* `http://twitter.com/` in `Have a look at http://twitter.com/`
* `twitter.com` in `Have a look at twitter.com`
* `me@domain.com` in `Contact me@domain.com`

Note that LinkHunter is meant to extract links from user's input but not to strictly validate urls or emails.
For example, while `user@domain` is a correct email address, it won't match it but would work with `user@domain.com`.

When searching for "user typed" links, it will make sure to break on punctuation mark so `twitter.com` is properly matched in `Have a look at twitter.com!` and not `twitter.com!`.
It could be an issue if an user tries to type `twitter.com?some=params` but we assume that an user that is aware of the query parameter thing is also aware of the need of a protocol.
Adding a protocol solve the issue and match the url properly (`http://twitter.com?some=params`).

## Features

LinkHunter considers three types of links:

* copy/paste: `http://site.com/some/sub/path/to/article-title?some=tracker`
* user typed: `site.com/articles`
* email: `email@domain.com`

With that, it's able to:

* Shorten `http://site.com/some/sub/path/to/article-title?some=tracker` to `site.com/some...`
* Beautify `http://site.com/some/sub/path/to/article-title?some=tracker` to `site.com/.../article-title`
* Transform `Have a look at site.com and say hello@domain.com` to `Have a look at <a href="http://site.com" target="_blank">site.com</a> and say <a href="mailto:hello@domain.com">hello@domain.com</a>`

These are just a few of LinkHunter's capabilities, have at look at the [documentation](https://github.com/Zhouzi/LinkHunter#documentation) for more details.
## Developing

### Bootstrapping Workspaces

Workspaces need 3 directories: `bin`, `pkg`, & `src`. Keep all packages and source in the same workspace.

Set `GOPATH` and add `bin` to `PATH`:

```bash
export SRCDIR=$HOME/src
export GOPATH=$SRCDIR/go-dev
export PATH=$PATH:$GOPATH/bin
```

Verify the installation works by typing `go env`.

### Packages

Create a namespace based on your Github account name. For example, mine is `src/github.com/jschairb`. All my packages will be inside that namespace.

## Go Commands

* `go build`: compiles the package.
* `go env`: see the environment go operates under.
* `go install`: compiles and 'installs' the current package so it is available globally on the system.

## Resources

* [Effective Go](https://golang.org/doc/effective_go.html)
* [GoLang.org](http://golang.org/)
* [Go By Example](https://gobyexample.com/)
* [Go in Production](http://peter.bourgon.org/go-in-production/)
* [Go Style Guide](https://github.com/golang/go/wiki/CodeReviewComments)
* [How To Write Go Code](https://golang.org/doc/code.html)
* [Official Documentation](https://golang.org/doc/)

### Videos

* [Writing, building, installing, and testing Go code](https://www.youtube.com/watch?v=XCsL89YtqCs)
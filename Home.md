# golang-tooling

`ghcr.io/twistingmercury/golang-tooling` is a Docker image: `golang:alpine` with
the Go security and lint tools already installed. You use it as the build stage
of your own Dockerfile. The checks and the build run inside that Dockerfile, so
a failing check fails the build, and nothing needs installing on your machine or
on the CI runner. The examples here show how I use it. Take what helps and
change the rest to fit your project.

## Pages

- [Getting Started](Getting-Started): pin the image, write a build stage, and
  run your first build with `build.sh`
- [The Tools](The-Tools): what each check does and the order they run in
- [Building Packages](Building-Packages): libraries, verified and never shipped
- [Building CLIs](Building-CLIs): cross-compiled binaries, written to a folder
- [Building Services](Building-Services): an HTTP service in a small non-root
  image
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting): image size, pinning, and
  common build errors

For how the image itself is built and published, see the
[README](https://github.com/twistingmercury/docker-golang-tooling#readme).

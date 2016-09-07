## Theming

Unless if you are happy with the out-of-the-box Open ONI look, you will probably want a theme!

Take a look at the following pages to get started on your own theme:

- [[Creating a New Theme]]
- [[Add a Page]]
- [[Customize CSS]]

### Theming development notes

In order to work on the theme within the docker development environment, you will need to recollect static files (CSS, theme images, etc) when you make changes. The command to do this is on the [[Docker-Examples#rebuild-static-files]] page. It will look something like: 

```
docker exec -it openoni-dev manage collectstatic --noinput
```

The static files are stored in the root of the project, in .static-files.
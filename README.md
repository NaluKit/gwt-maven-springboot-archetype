<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/branding/gwt-springboot-banner-dark.svg">
    <img src="docs/branding/gwt-springboot-banner.svg" alt="gwt-maven-springboot-archetype" width="480">
  </picture>
</p>

# gwt-maven-springboot-archetype

This project contains a Maven archetype for modular GWT projects using Spring Boot. The repo is based on the
implementation of Thomas Broyer's [gwt-maven-archetypes](https://github.com/tbroyer/gwt-maven-archetypes).

If you are looking for the original archetype creator or would prefer another backend/implementation, please visit:
[gwt-maven-archetypes](https://github.com/tbroyer/gwt-maven-archetypes).

## How to use

### Generate a project

```shell
mvn archetype:generate -DarchetypeGroupId=io.github.nalukit.archetype -DarchetypeVersion=LATEST -DarchetypeArtifactId=<artifactId>
```

where the available `<artifactId>` is:

* `clean-modular-springboot-webapp`

    * Generates a clean Spring Boot multi Maven module project without any example code.
    * This is the best way to start if you understand how things work and want to start your own project.

* `modular-springboot-webapp`

    * Generates a Spring Boot multi Maven module project with example code.
    * The example is similar to the one from the GWT project.
    * This is the best way to start if you want to see how things are working.

The generated project will use the following versions:

* Java 17
* GWT 2.13.1
* Spring Boot 4.2.1

> 📝 Maven 3.9.0 or later is required.

### Start the development mode

Change directory to your generated project and issue the following commands:

1. In one terminal window: `mvn gwt:codeserver -pl *-client -am`
1. In another terminal window: `mvn spring-boot:run -pl *-server -am` 

> 📝 The `-pl` and `-am` are not strictly necessary, they just tell Maven not to build the client module when you're
dealing with the server one, and vice versa.

Once both are server are running, enter http://localhost:8080 in a browser window.

> 📝 Both servers are running when the code server outputs `The code server is ready at http://127.0.0.1:9876/`
and the Spring Boot server outputs `Started Application in xxx seconds`.

## Build a release

After you have generated your project from the above steps, you can create a release build and check if it works.

Change directory to your generated project (the directory that contains the `*-client`, `*-server` and `*-shared`
modules) and issue the following commands:

```shell
mvn clean package
java -jar *-server/target/*.war
```

> 📝 These commands work in a generated project only, not in a clone of this repository. The jar files of the archetypes
are project templates and can not be started. To test the archetypes themselves, see [Contributing](#contributing).

Open http://localhost:8080 in a browser window to test your release build.

## Contributing

If you want to hack on / contribute to the archetypes, you can:

```shell
git clone https://github.com/NaluKit/gwt-maven-springboot-archetype
cd gwt-maven-springboot-archetype
```
Make your changes, and run:

```shell
mvn clean verify
```

This will generate sample apps that can be found in both the `clean-modular-springboot-webapp` and
`modular-springboot-webapp` directories, in the `target/test-classes/projects/basic-webapp/project/basic-webapp`
directory.

To start the generated sample app with the example code, run:

```shell
java -jar modular-springboot-webapp/target/test-classes/projects/basic-webapp/project/basic-webapp/basic-webapp-server/target/basic-webapp.war
```

and open http://localhost:8080 in a browser window. To start the other sample app, replace the leading
`modular-springboot-webapp` with `clean-modular-springboot-webapp`.

> 📝 The sample app of `clean-modular-springboot-webapp` shows an empty page, because it does not contain any example code.

You can also install your modified version of the project locally:

```shell
mvn clean install
```

Then use the `mvn archetype:generate` command from above, except for the `-DarchetypeVersion` argument which you'll
replace with `HEAD-SNAPSHOT`.

## Releasing the archetypes

Releases are done with the [Release](.github/workflows/release.yaml) workflow:

1. On GitHub, open *Actions* → *Release* → *Run workflow* and select the `main` branch.
1. Select the archetype to release. The version is the date of today, unless you enter another one.
1. Run it with *Dry run* first. This builds, tests and signs everything, but does not upload anything.
1. Run it again without *Dry run*. This uploads the archetypes to Maven Central and pushes the tags.
1. Check the deployment at https://central.sonatype.com/publishing/deployments and publish it there.

> 📝 Nothing is published automatically. If you drop a deployment instead of publishing it, delete its tags too, otherwise
the same version can not be released again.

The workflow needs the secrets `CENTRAL_TOKEN_USERNAME`, `CENTRAL_TOKEN_PASSWORD`, `OSSRH_GPG_KEY` and
`OSSRH_GPG_SECRET_KEY_PASSWORD_NALUKIT_GITHUB_USER`.

## To get in touch with the developer
Please visit use us at [Nalu Gitter room](https://gitter.im/Nalukit42/Lobby).

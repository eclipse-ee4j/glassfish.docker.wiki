# New Version in Docker Hub Container Image Library

1. Release [Eclipse GlassFish](https://github.com/eclipse-ee4j/glassfish) and change the `glassfish.version` property in this repository.
2. Check the latest available eclipse-temurin version [applicable](https://hub.docker.com/_/eclipse-temurin/tags?page=&page_size=&ordering=&name=17) and update the `docker.baseImage` property.
3. Run the build for changed images, example:
   ```
   mvn clean verify
   ```
4. Commit and push and merge to main branch.
5. Fork/Update the `docker-library/official-images` repository and replace the `library/glassfish` file
   with the file from the `target` directory
   * Don't forget to update the `GitCommit` line with the commit id
   * Don't forget to add the `latest` tag to the latest version (as the first one) and remove it
     from the previous version.
4. Visit the `docker-library/docs` repository and replace the contents of the `glassfish` directory with the contents of the `target/classes/docs` directory

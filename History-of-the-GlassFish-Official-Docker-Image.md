The original official [GlassFish](https://hub.docker.com/_/glassfish) image was created in 2014 by the AWS under the Elastic Beanstalk project and contained Oracle GlassFish distributions version 4.0 and 4.1. However later the official image was abandoned and marked as deprecated at DockerHub.

In 2023 the company OmniFish created [own docker image](https://hub.docker.com/r/omnifish/glassfish) available as `omnifish/glassfish` for versions from 7.0.0 to 7.0.15. The OmniFish company is highly active in the Eclipse GlassFish project and also Jakarta EE.

In July 2024 the OmniFish company donated it to the Eclipse Foundation. 

In August 2024, the first Official Eclipse GlassFish Docker Image was released, containing version 7.0.16 and supporting **amd64** and **arm64** architectures. Later, the same image supported running GlassFish in "embedded" mode, which is almost identical to running Embedded GlassFish from the command line.

In January 2026, the first Docker Image for Embedded GlassFish was released, containing version 7.1.0 and supporting **amd64** and **arm64** architectures. This replaced "embedded" mode in the GlassFish Server Docker Image, which dropped support for it in version 7.1.0.
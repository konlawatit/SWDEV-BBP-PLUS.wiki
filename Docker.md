### Build and push Docker image
* Frontend 1.0 https://hub.docker.com/r/konlawatit/team-13-frontend
* Backend 1.0 https://hub.docker.com/r/konlawatit/team-13-backend

### สรุปการสร้าง Dockerfile



### สรุปเอกสารเรื่อง Best practices for writing Dockerfiles

Exclude with .dockerignore
To exclude files not relevant to the build (without restructuring your source repository) use a .dockerignore file. This file supports exclusion patterns similar to .gitignore files. For information on creating one, see the .dockerignore file.

Don’t install unnecessary packages
To reduce complexity, dependencies, file sizes, and build times, avoid installing extra or unnecessary packages just because they might be “nice to have.” For example, you don’t need to include a text editor in a database image.
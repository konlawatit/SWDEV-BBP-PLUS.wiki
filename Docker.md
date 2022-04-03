### Build and push Docker image
* Frontend 1.0 https://hub.docker.com/r/konlawatit/team-13-frontend
* Backend 1.0 https://hub.docker.com/r/konlawatit/team-13-backend

### [สรุปการสร้าง Dockerfile](https://github.com/konlawatit/SWDEV-BBP-PLUS/wiki/%E0%B8%AA%E0%B8%A3%E0%B8%B8%E0%B8%9B%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%AA%E0%B8%A3%E0%B9%89%E0%B8%B2%E0%B8%87-dockerfile)




### สรุปเอกสารเรื่อง Best practices for writing Dockerfiles

Exclude with .dockerignore
To exclude files not relevant to the build (without restructuring your source repository) use a .dockerignore file. This file supports exclusion patterns similar to .gitignore files. For information on creating one, see the .dockerignore file.

Don’t install unnecessary packages
To reduce complexity, dependencies, file sizes, and build times, avoid installing extra or unnecessary packages just because they might be “nice to have.” For example, you don’t need to include a text editor in a database image.

Dockerfile instructions
These recommendations are designed to help you create an efficient and maintainable Dockerfile.
FROM
Dockerfile reference for the FROM instruction
Whenever possible, use current official images as the basis for your images. We recommend the Alpine image as it is tightly controlled and small in size (currently under 6 MB), while still being a full Linux distribution.
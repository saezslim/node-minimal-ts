
# Node + Typescript

This is my minimal configuration for Node and TypeScript. I'm building this because I'm working toward becoming a developer. I recently watched an interview where a dev used their own templates to work incredibly fast; that was a game-changer for me. I realized that if I keep starting everything from scratch, I'm cooked.


## 🚀 About Me
I’m a Chilean Engineer (that’s my degree, and I’m working hard to live up to the title) on a mission to become the best developer I can be. I really enjoy learning, and if someone pays for my work, I think it’s a great start for my path.


## Installation

I suggest using pnpm; it enhances project security by allowing us to use flags that prevent accidental dependency updates.

```bash
  pnpm install --frozen-lockfile
```
I have also included a pnpm-workspace.yaml with a minimumReleaseAge: 1440 policy. This ensures that we only use dependencies that have been out for at least 24 hours, adding a security buffer against faulty or malicious 'day-zero' releases.
    
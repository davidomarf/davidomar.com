---
title: David Omar's resume
layout: resume
position: Software Engineer
excerpt: >

  Software engineer focused on **developer experience**, internal platforms, and
  frontend infrastructure.


  I build tools that make software development more consistent, predictable, and
  efficient, with experience across `React`, `TypeScript`, monorepos, design
  systems, `GraphQL`, `Java`, and web performance.


  I enjoy working across the stack, from gathering feedback and shaping product
  direction to building features, improving developer workflows, and supporting
  systems in production.


  Strongly focused on **Development Experience**, **Web Performance**, and
  **Technical Writing**.
experience:
  - company: "[Netflix](https://about.netflix.com/en)"
    position: Software Engineer
    period: Jan 2023 – Oct 2026
    stack:
      - React
      - TypeScript
      - Turborepo
      - GraphQL
      - Java
    achievements:
      - Led the migration of a shared design system and approximately 10 applications to a new major version, establishing a multi-version build environment that enabled incremental adoption while preserving build, type-checking, and test compatibility.
      - Transformed an engineering-oriented CDC diff viewer into a user-facing Activity Log, mapping existing change types to purpose-built renderers within a reusable, configurable component suite adopted across Netflix Studio teams.
      - Extended Activity Log support beyond CDC to manually triggered events, including bulk changes and cross-service operations where CDC was impractical.
      - Identified cross-organizational dependencies and delivery blockers, coordinating stakeholders and engineering teams to resolve data completeness, hygiene, and integration requirements.
      - Reduced engineering scope by proposing simpler alternatives that preserved product requirements and gained stakeholder approval.
      - Served as Title Launch Management's primary technical point of contact for library, dependency, versioning, and CI/CD issues, maintaining repository-support tooling and troubleshooting production incidents involving frontend and Java backend systems to restore live title availability.
  - company: "[GBM Grupo Bursátil Mexicano](https://gbm.com)"
    position: Front-end Engineer
    period: Dec 2020 – Dec 2022
    location:
    stack:
      - Angular
      - NestJS
      - TypeScript
      - Socket.IO
      - RxJS
    # annotation:
    #   GBM is the largest stock broker in Mexico, with more than **3.8M
    #   investment accounts**, and over **$1T MXN operated in 2021**.
    achievements:
      - - Led the migration of an 8-year-old AngularJS project from Gulp to
          Webpack.
        - Upgraded our tech stack (Vanilla JS and CSS ⟶ ES2020, TypeScript, and
          Sass).
        - Reduced non-cold start re-compilation time for development builds
          **from 20s to <1s**.
        - Simplified the build process by reducing the number of commands that
          had to be ”manually” run.
      - - Led the continuous upgrade of a core application (>120k weekly active
          users) from Angular v4 to v9.
        - Reduced initial bundle size, loading times, and crash rate, which
          improved Apdex score from .6 to .85.
        - Documented the core architecture of the application using Sphinx.
        - Created a project-specific roadmap to keep up with the upgrades up to
          Angular 14
      - - Improved client-side performance across multiple frontend projects by
          adding compression
        - Configured CachePolicies on AWS CloudFront to accept Brotli and Gzip
          encoding
        - Updated Webpack configurations to run compression on the generated
          bundles
        - Reduced the initial JS and CSS bundle size across all projects to 15%
          of the original size (avg.)
      - Participated in candidate selection by conducting technical interviews,
        reviewing take-home assignments, and mentoring new interviewers.
  - company: "[Umvel](https://umvel.com)"
    position: Front-end Developer
    period: Feb 2020 – Dec 2020
    location:
    stack:
      - React
      - AngularJS
      - Angular 2+
      - TypeScript
      - RxJS
      - WebSockets
      - Unit Testing
    achievements:
      - Core developer of [an open-source frontend
        library](https://grupojaque.gitlab.io/jaqueoss/front-commons/docs/index).
      - Developed a one-to-many real-time chat for messages, files, and images,
        with permissions for creating chat groups.
      - Wrote scripts to seed mock content, users, and interactions with
        different information and progress in the database, making testing and
        development faster.
projects:
  # - name: "[Racegex.io](https://racegex.io)"
  #   wip: true
  #   repo: daque-dev/racegex
  #   stack:
  #     - React
  #     - TypeScript
  #     - WebSockets
  #     - Go
  #   description:
  #     Web-based game to learn, practice, and compete using regular expressions
  #   achievements:
  #     - Connect two users in a room, and when the two are ready, load the same
  #       problem for both.
  #     - Write a regular expression and get instant visual feedback as-you-type
  #       to see how well it solves the problem tests.
  #     - See how well your opponent is doing, just by watching how many tests
  #       they have solved.
  - name: "[Ginpar](https://ginpar.readthedocs.io/en/stable/)"
    repo: davidomarf/ginpar
    stack:
      - Python
      - Jinja2
      - Click
      - (Some) Vanilla JS
    achievements:
      - Convert P5.js scripts into interactive pages that let you control the
        script parameters in a GUI.
      - Templating engine to generate the interactive GUI using YAML files to
        specify the controls.
      - Generate buttons for value randomization, sketch regeneration, and image
        download with seeding information.
      - CLI commands to initialize projects and sketches; build projects, and
        start a live reloading server.
extra: >
  - **Open source and technical communication:** Designed, developed, and
    documented [Ginpar](https://ginpar.readthedocs.io/en/stable/), a framework
    for turning generative-art scripts into interactive applications.

  - **Technical talk:** Gave a talk on [Introduction to generative
    art](/talks/eventloop-2019-09/).

  - **Writing:** I write about software, learning, and creative coding on
    [my blog](/#writings) and maintain
    [generativemistakes.art](https://generativemistakes.art).
---

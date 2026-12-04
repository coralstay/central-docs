---
name: feedback-build-tool-gradle
description: "User wants Gradle, not Maven, for Java/Spring practice projects"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: e06aa1d1-190f-4c97-b875-fc87c45095c6
  modified: 2026-08-18T03:29:28.681Z
---

Use Gradle as the build tool for Java/Spring projects in `~/claude-code-training`, not Maven.

**Why:** User rejected an initial `mvn -version` check and said to use Gradle instead ("그레이들로 해줘"). No further reasoning given, but it's a clear tool preference.

**How to apply:** When scaffolding any Spring Boot project in this curriculum ([[project_claude_code_curriculum]]), default to `build.gradle` (or `.kts`) + `gradlew`, never `pom.xml`, unless the user asks otherwise for a specific module.

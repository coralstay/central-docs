---
name: jls-project-scaffold
description: How the jls repo is structured for studying the Java Language Specification (JLS 25) chapter by chapter
metadata: 
  node_type: memory
  type: project
  originSessionId: 5bb760d8-9d55-4189-9794-a94f1ec50495
  modified: 2026-08-19T06:17:20.202Z
---

This repo (`com.coralstay`, Gradle + JUnit 5) is used to study `jls-spec/jls25.pdf` (JLS, Java SE 25 Edition) by writing code and tests section-by-section, one chapter at a time, starting from Chapter 3 (Lexical Structure).

- All 19 chapters (1–19) got a package under `com.coralstay.jls.chapterNN.slug`, e.g. chapter 3 → `chapter03.lexicalstructure`, chapter 14 → `chapter14.blocksstatementsandpatterns`. Mirrored identically under `src/main/java` and `src/test/java`.
- Each chapter package has a `package-info.java` whose Javadoc lists that chapter's real TOC sections (extracted from the PDF, not invented) as a study checklist.
- `examples` sub-packages (`chapterNN.slug.examples`) for the chapter-capstone program are NOT pre-created for all 19 chapters — only added when a given chapter is actually finished, per the user's stated workflow ("장이 끝나면 예제프로그램 하나씩 만들거야").
- Build: `java.toolchain` set to Java 25 (Temurin 25.0.2 installed locally via asdf), and `--enable-preview` is applied to all `JavaCompile` tasks plus `tasks.test` jvmArgs, since JLS 25 covers current preview features.

**Why:** User is learning the JLS interactively — read the spec chapter/section, then write matching code + JUnit tests to verify understanding, then a capstone example at the end of each chapter.

**How to apply:** When asked to continue the JLS study (e.g. "3장 계속하자", "다음 섹션"), put new code/tests in the matching `chapterNN.slug` package (see mapping above — full mapping is in the plan file this session wrote, or just re-derive from `package-info.java` files already in the repo). Don't create example packages preemptively for chapters not yet started.

## Per-chapter runnable skeleton (added after initial scaffold)

Every chapter package also got, generated via a one-off script (`/private/tmp/.../scratchpad/gen_chapters.py`, not kept in the repo):
- `<ClassBase>Demo.java` (e.g. `LexicalStructureDemo` in chapter03) — a `public final class` with a private no-arg constructor and `public static void main(String[] args)`. One `private static void <sectionMethod>()` stub per top-level TOC section (X.Y, not X.Y.Z) of that chapter, called in order from `main`. Runnable standalone: `java --enable-preview -cp build/classes/java/main com.coralstay.jls.chapterNN.slug.<ClassBase>Demo`.
- `<ClassBase>DemoTest.java` (mirrored test package) — one `@Test` per matching section, currently `@Disabled("TODO: JLS §X.Y ... - 모든 케이스 검증 필요")` with a `fail("not yet implemented")` body.

**Why:** User wants to type real code into each chapter independently of the others, run each chapter's demo standalone, and eventually write exhaustive tests (boundary values, exceptions, compile-errors) per section — not just happy-path checks.

**How to apply:** When implementing a section, fill in the matching stub method's body in `<ClassBase>Demo.java`, then in `<ClassBase>DemoTest.java` remove the `@Disabled` line for that section, replace `fail(...)` with real assertions, and add further `@Test` methods in the same class for edge cases the spec calls out — a single stub test per section is not enough coverage, it's just the placeholder. Method names are derived from the section title in camelCase (e.g. "The if Statement" → `theIfStatement`); sub-subsections (3.10.1 etc.) don't have their own stub method — fold that content into the parent section's method/tests, or add new `@Test` methods to the existing test class as needed.

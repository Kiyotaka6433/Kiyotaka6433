<div align="center">

# Aryan Mori

**Java backend developer** · Computer science undergraduate, class of 2028

<samp>
/ <a href="https://kiyotaka6433.github.io/">portfolio</a>
/ <a href="https://kiyotaka6433.github.io/demos/">live demos</a>
/ <a href="https://aryanmori.hashnode.dev">blog</a>
/ <a href="https://central.sonatype.com/artifact/io.github.kiyotaka6433/fetchwise-spring-boot-starter">maven central</a>
/ <a href="https://pypi.org/project/backedby/">pypi</a> /
</samp>

</div>

<br>

I build tools for slow databases, wasteful caches and answers nobody can check. I test them on real
applications and real traffic, and I publish the results, including the cases where they don't help.

### Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Kiyotaka6433/fetchwise">fetchwise</a></h4>
      <b>Finds the hidden database queries that slow down Java web apps.</b>
      <br><br>
      <a href="https://github.com/Kiyotaka6433/fetchwise"><img src="demo/fetchwise-demo.gif" alt="fetchwise reporting a repeated query while Spring PetClinic is used" width="100%"></a>
      <br><br>
      Add it to a Spring Boot application and it lists the pages that ask the database the same thing over
      and over, with the fix for each one. It can also apply the fix itself: 78% fewer queries on one app.
      <br><br>
      <code>Java</code> <code>Spring Boot</code> <code>Hibernate</code> <code>PostgreSQL</code>
      · <a href="https://kiyotaka6433.github.io/demos/fetchwise/">try it in your browser</a>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Kiyotaka6433/veloc">VeloCache</a></h4>
      <b>Gets more out of a cache by storing less in it.</b>
      <br><br>
      <a href="https://github.com/Kiyotaka6433/veloc"><img src="demo/veloc-demo.gif" alt="Two caches answering the same requests, one of them choosing what to store" width="100%"></a>
      <br><br>
      A web cache that decides what is worth keeping. On real Wikipedia image traffic it served 1.8 times
      as many requests from memory as Redis with LRU eviction, with 80% fewer writes.
      <br><br>
      <code>Java</code> <code>Spring Boot</code> <code>Redis</code> <code>LightGBM</code>
      · <a href="https://kiyotaka6433.github.io/demos/velocache/">try it in your browser</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Kiyotaka6433/backedby">backedby</a></h4>
      <b>A research assistant that has to show its evidence.</b>
      <br><br>
      <a href="https://github.com/Kiyotaka6433/backedby"><img src="demo/michael-demo.gif" alt="Searching notes, then claims with their quotes and scores" width="100%"></a>
      <br><br>
      Ask a question and every sentence of the answer comes with an exact quote from a source. A second
      model checks each one and removes what the quote doesn't support. Runs offline on a laptop.
      <br><br>
      <code>Python</code> <code>FastAPI</code> <code>Next.js</code> <code>Ollama</code>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Kiyotaka6433/backedby/tree/main/backedby">backedby checker</a></h4>
      <b>Checks whether your sources really say what you wrote.</b>
      <br><br>
      <a href="https://github.com/Kiyotaka6433/backedby/tree/main/backedby"><img src="demo/backedby-demo.gif" alt="backedby finding four sentences the notes do not back" width="100%"></a>
      <br><br>
      The checker from backedby as a command of its own. Point it at a text and a folder of files, and it
      marks each sentence as backed or not, with the quote.
      <br><br>
      <code>pip install backedby</code>
      · <a href="https://kiyotaka6433.github.io/demos/backedby/">try it in your browser</a>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h4><a href="https://github.com/Kiyotaka6433/dsa-lodestar">Lodestar</a></h4>
      <b>Shows why an algorithm works, one step at a time.</b>
      <br><br>
      <div align="center"><a href="https://github.com/Kiyotaka6433/dsa-lodestar"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Kiyotaka6433/dsa-lodestar/main/.github/media/hero-dark.webp"><img src="https://raw.githubusercontent.com/Kiyotaka6433/dsa-lodestar/main/.github/media/hero-light.webp" alt="A Voronoi diagram, a red-black tree and a maze search running step by step" width="62%"></picture></a></div>
      <br>
      335 algorithms run on your own input beside their C++ code. The VS Code extension opens LeetCode
      problems and finds a small input that breaks your solution.
      <br><br>
      <code>JavaScript</code> <code>C++</code> <code>VS Code</code>
      · <a href="https://dsa-lodestar.aryanmori.workers.dev">try it in your browser</a>
      · <a href="https://marketplace.visualstudio.com/items?itemName=aryanmori.dsa-lodestar">get the extension</a>
    </td>
  </tr>
</table>

### Writing and open source

- [The N+1 fix that loads your whole table](https://aryanmori.hashnode.dev/the-n-1-fix-that-loads-your-whole-table-until-hibernate-7-4): the usual advice for a slow list page can read every row, until Hibernate 7.4
- [When caching less gives more hits](https://github.com/Kiyotaka6433/veloc/blob/main/docs/when-caching-less-gives-more-hits.md): why storing everything fills a cache with things nobody asks for again
- [Redisson, pull request 7535](https://github.com/redisson/redisson/pull/7535) (merged): Spring transactions are no longer committed after an inner method has failed
- [Redisson, pull request 7531](https://github.com/redisson/redisson/pull/7531) (merged): asynchronous caching no longer stores null when null values are turned off
- [Spring PetClinic, pull request 2772](https://github.com/spring-projects/spring-petclinic/pull/2772) (open): the new-pet form runs 2 database queries instead of 9

### Tools I use

<a href="https://github.com/Kiyotaka6433?tab=repositories"><img src="https://skillicons.dev/icons?i=java,spring,hibernate,postgres,redis,gradle,docker,githubactions,python,fastapi,nextjs" alt="Java, Spring, Hibernate, PostgreSQL, Redis, Gradle, Docker, GitHub Actions, Python, FastAPI, Next.js" height="40"></a>

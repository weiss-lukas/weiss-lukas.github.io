<style>
  .publications .abbr > abbr,
  .publications .abbr:not(:has(> :not(abbr))) {
    display: none;
  }
</style>

<script>
  for (const paper of document.querySelectorAll(".publications .bibliography > li")) {
    const title = paper.querySelector(".title");
    const doi = paper.querySelector('.links a[href^="https://doi.org/"]');
    const abstract = paper.querySelector(".links a.abstract");

    if (title && doi && !title.querySelector("a")) {
      const link = document.createElement("a");
      link.href = doi.href;
      link.append(...title.childNodes);
      title.append(link);
    }

    if (abstract && abstract.textContent.trim() === "Abs") {
      abstract.textContent = "Abstract";
    }
  }
</script>

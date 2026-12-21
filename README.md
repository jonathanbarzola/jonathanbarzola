<p align="center">
  <img src="./assets/lima-coast.jpg" width="100%" alt="Illustrated panorama of Lima’s Costa Verde at blue hour">
</p>

<h1 align="center">Jonathan Barzola</h1>

<p align="center">
  <strong>AI Engineer at BBVA Perú</strong> · Lima, Peru
</p>

<p align="center">
  <a href="#featured-project">Featured project</a> ·
  <a href="#selected-impact">Selected impact</a> ·
  <a href="#aws-certifications">AWS certifications</a> ·
  <a href="https://www.linkedin.com/in/jonathanbarzola/">LinkedIn</a>
</p>

I have four years of experience across cloud data engineering and AI, from building data platforms to deploying generative AI systems for banking. My focus is **retrieval-augmented generation (RAG), AI agents, and LLM evaluation**.

## Featured project

### AsesorIA · Public engineering pilot

I built a Spanish-language research assistant for public financial filings. It searches English- and Spanish-language documents, links answers to the passages it used, and can abstain when the evidence is insufficient. The repository includes a reproducible evaluation with test fixtures and published results from hosted-model runs.

[Source code](https://github.com/jonathanbarzola/asesoria-ai-engineer) · [Architecture](https://github.com/jonathanbarzola/asesoria-ai-engineer/blob/main/docs/architecture.md) · [Evaluation results](https://github.com/jonathanbarzola/asesoria-ai-engineer#what-has-been-verified)

## Selected impact

### BBVA Perú

- **About 94% less time spent on manual HR searches.** Built a RAG assistant that answers employees’ questions in Google Chat using ServiceNow articles.
- **Foreign exchange intelligence in production.** Designed the architecture and led a cross-functional team from proof of concept to launch. The system transcribes trading-desk audio and extracts structured information for analysis.
- **Loan document validation brought in-house.** Built a generative AI workflow to classify loan documents, extract key fields, and validate submissions, replacing a third-party service.
- **ADA migration to AWS.** Helped move analytics workloads to AWS and enable unstructured data ingestion. The global ADA platform handles **8.4 PB of data** and **30,000+ active datasets**. [BBVA’s rollout report](https://www.bbva.com/en/innovation/bbva-completes-its-global-move-to-the-cloud-with-a-single-data-and-artificial-intelligence-platform/) · [My account of the migration](https://es.linkedin.com/posts/jonathanbarzola_bbva-ada-aws-activity-7390563085528477696-QM4E)
- **30 engineers earned AWS certifications.** Designed the learning path and led the training program for BBVA Perú engineers.

### Rappi

- **20% lower Snowflake costs.** Tuned compute and queries. I also automated support workflows in Python, bringing average ticket processing time down to **five minutes**.

## Technical stack

| Area | Tools and practices |
| :--- | :--- |
| **Generative AI** | Amazon Bedrock, LangGraph, LangChain, MCP, Bedrock Guardrails |
| **Retrieval** | OpenSearch, pgvector, Pinecone, hybrid search, reranking |
| **Evaluation and LLMOps** | Ragas, LangSmith, Langfuse, golden datasets, regression testing, agent trajectory evaluation |
| **Data engineering** | Python, SQL, Apache Spark, Airflow, dbt, Snowflake, Amazon S3 |

## AWS certifications

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://www.credly.com/badges/52587a1a-9b46-4aeb-bdd0-d7a3cea51c88/public_url">
        <img src="https://images.credly.com/size/340x340/images/52c6e5ac-9516-4944-a4df-e31b23c9bbf2/linkedin_thumb_blob" alt="" width="96"><br>
        <strong>Generative AI Developer</strong><br>
        Professional
      </a>
    </td>
    <td align="center" width="50%">
      <a href="https://www.credly.com/badges/a991c321-1fc5-4f5e-b13d-32b96b268b6e/public_url">
        <img src="https://images.credly.com/size/340x340/images/2d84e428-9078-49b6-a804-13c15383d0de/linkedin_thumb_image.png" alt="" width="96"><br>
        <strong>Solutions Architect</strong><br>
        Professional
      </a>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="https://www.credly.com/badges/bbbe79bd-db26-4a5b-9f6f-0885af9b6a1d/public_url">
        <img src="https://images.credly.com/size/340x340/images/1a634b4e-3d6b-4a74-b118-c0dcb429e8d2/linkedin_thumb_image.png" alt="" width="96"><br>
        <strong>Machine Learning Engineer</strong><br>
        Associate
      </a>
    </td>
    <td align="center">
      <a href="https://www.credly.com/badges/18991b62-d530-4aef-b820-f869922e2e6a/public_url">
        <img src="https://images.credly.com/size/340x340/images/e5c85d7f-4e50-431e-b5af-fa9d9b0596e7/linkedin_thumb_image.png" alt="" width="96"><br>
        <strong>Data Engineer</strong><br>
        Associate
      </a>
    </td>
  </tr>
</table>

<!--
README design notes

- Make the cover personal. The Lima panorama gives the profile a sense of place. Keep the name and role in readable HTML. Inspired by Braydon Coyer’s custom header. https://github.com/BraydonCoyer/BraydonCoyer
- Lead with a result, then name the engineering work behind it. Inspired by Ashish Gupta’s impact section. https://github.com/ashish-code/ashish-code
- Label a pilot as a pilot and state what its evaluation covers. Inspired by Joshua Polaprayil’s case-study labels. https://github.com/JoshPola96/JoshPola96
- Link directly to the artifacts a reader can inspect: code, architecture, results, and credential records. Inspired by Simon Willison’s links to work and releases. https://github.com/simonw/simonw
- Use a short navigation row, meaningful alt text, and a local cover asset. Review the profile at a narrow width and in light and dark mode when making layout changes. https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/quickstart-for-writing-on-github

Cover created with the built-in ImageGen tool. Prompt:
> Create a wide editorial cover image for a professional GitHub profile of an AI engineer based in Lima, Peru. A low, side-on aerial view of Lima’s Costa Verde cliffs and curved Pacific coastline at blue hour, with cool coastal haze, sparse warm city lights, and a restrained fine teal contour-line overlay across the water suggesting data flowing through a system. It should feel like real architectural photography with a subtle information-design layer, calm, confident, and human. Use a deep ink navy and ocean teal palette with a little amber. Compose it as a very shallow panoramic ribbon, with all important shapes across the middle 40% of image height for a ~5:1 crop from the center. The cliffs and city stay to the right and the dark ocean to the left. Full bleed. No lettering, logos, watermarks, faces, robots, mockup frames, or decorative circuitry.
-->

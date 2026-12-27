<h1 align="center">Yanchao Hu · Academic Homepage</h1>

<div align="center">

[![Live Site](https://img.shields.io/badge/Homepage-Online-brightgreen)](https://felix-orion.github.io/YanchaoHu.github.io/)
[![GitHub](https://img.shields.io/badge/GitHub-Felix--Orion-181717?logo=github)](https://github.com/Felix-Orion)
[![Email](https://img.shields.io/badge/Email-yanchaohu%40nuist.edu.cn-blue)](mailto:yanchaohu@nuist.edu.cn)
[![License](https://img.shields.io/github/license/Felix-Orion/YanchaoHu.github.io)](LICENSE)

**Live homepage:** https://felix-orion.github.io/YanchaoHu.github.io/

</div>

<p align="center">
    <img src="docs/screenshot.png" width="100%"/>
</p>

## About Me

I am **Yanchao Hu (胡彦超)**, an undergraduate in Computer Science and Technology at **Nanjing University of Information Science & Technology (NUIST)**. My research focuses on **AI security**, especially backdoor attacks and defenses for quantized and multimodal models.

- **Research interests**: quantization-conditioned backdoors, zero-shot model purification, model copyright protection, multimodal model security
- **Email**: [yanchaohu@nuist.edu.cn](mailto:yanchaohu@nuist.edu.cn)
- **Location**: Nanjing, China

## Repository Structure

| Path | Purpose |
| --- | --- |
| `_config.yml` | Site settings, author info, SEO and analytics configuration |
| `_pages/about.md` | Homepage content: intro, news, research, awards, education |
| `_data/` | Navigation and UI data files |
| `_includes/`, `_layouts/`, `_sass/`, `assets/` | Theme templates and styling |
| `images/` | Avatar and favicon assets |
| `google_scholar_crawler/` | GitHub Action scripts that sync Google Scholar citation stats |

## Local Development

1. Clone the repository.

```bash
git clone https://github.com/Felix-Orion/YanchaoHu.github.io.git
cd YanchaoHu.github.io
```

2. Install the Jekyll environment (`Ruby`, `RubyGems`, `GCC`, `Make`) following the [Jekyll installation guide](https://jekyllrb.com/docs/installation/#requirements).

3. Start the local server.

```bash
bash run_server.sh
```

4. Open http://127.0.0.1:4000 in your browser. Changes to source files trigger an automatic livereload.

## License & Acknowledgements

- This site is built on the [AcadHomepage](https://github.com/RayeRen/acad-homepage.github.io) template.
- AcadHomepage incorporates Font Awesome, which is distributed under the terms of the SIL OFL 1.1 and MIT License.
- AcadHomepage is influenced by [mmistakes/minimal-mistakes](https://github.com/mmistakes/minimal-mistakes) and [academicpages/academicpages.github.io](https://github.com/academicpages/academicpages.github.io), both distributed under the MIT License.
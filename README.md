<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:050608,35:17191D,70:454A52,100:9EA4AD&text=Excel%20AW&fontColor=FFFFFF&fontSize=60&fontAlignY=38&desc=Planilhas%20para%20a%20Alimentos%20Wilson&descAlignY=58&descSize=18" alt="Excel AW">

<img src="assets/app-icon/excel-aw.png" width="120" alt="Ícone do Excel AW">

### Edição personalizada de um editor de planilhas em Rust, em uso interno na Alimentos Wilson

<p>
  <img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/egui-UI-444444?style=for-the-badge" alt="egui">
  <img src="https://img.shields.io/badge/.xlsx-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="xlsx">
  <img src="https://img.shields.io/badge/WiX-MSI-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="MSI">
  <img src="https://img.shields.io/badge/licen%C3%A7a-MIT%20%2F%20Apache--2.0-9EA4AD?style=for-the-badge" alt="Licença MIT ou Apache-2.0">
</p>

<a href="#-sobre">Sobre</a> •
<a href="#-o-que-o-excel-aw-oferece">Recursos</a> •
<a href="#-instalação">Instalação</a> •
<a href="#-créditos-e-licença">Créditos</a>

</div>

---

## 📌 Sobre

O **Excel AW** é o sistema de planilhas de uso interno da **Alimentos Wilson**. Ele abre e salva arquivos `.xlsx`, tem fórmulas em português (`SOMA`, `SE`…) e um modelo pronto para a rotina da empresa: a **conferência de mercadorias recebidas**.

O Excel AW é uma edição do **[GridCraft](https://github.com/storytold/gridcraft)**, projeto de código aberto do ArtCraft Team. Caio Victor Rodrigues adaptou o GridCraft para a empresa, com marca própria, o modelo de conferência e o empacotamento, e o distribui aos funcionários pela [Central de Apps Alimentos Wilson](https://github.com/CaioRods/Launcher-Wilson).

<!-- 📸 Coloque aqui um print da planilha de conferência: ![Conferência](docs/print-conferencia.png) -->

## ✨ O que o Excel AW oferece

| | |
|---|---|
| 🏷️ **Marca Alimentos Wilson** | Ícone, nome e tela "Sobre" da empresa |
| 📋 **Modelo "Conferência de recebimento"** | Em **Arquivo → Novo**: registra notas fiscais, lotes e quantidades, calcula a diferença entre pedido e recebimento e destaca os itens que precisam de conferência |
| 🇧🇷 **Em português** | Fórmulas em português, com o idioma das fórmulas separado do idioma da interface |
| 📦 **Distribuição interna** | Instalador MSI para Windows x64, com atualização pela Central de Apps |

## 🧱 Tecnologia

O aplicativo, o motor de cálculo e a leitura dos arquivos são escritos em **Rust**. Uma planilha precisa recalcular células rapidamente e lidar com arquivos de estruturas variadas, e Rust permite controlar o custo dessas operações com o compilador verificando o uso da memória. O projeto é dividido em módulos (`crates/`) para fórmulas, cálculo, formatação de números, gráficos, leitura de `.xlsx`, PDF e interface.

## 📥 Instalação

Use a **[Central de Apps Alimentos Wilson](https://github.com/CaioRods/Launcher-Wilson)**: ela instala o Excel AW e o mantém atualizado. As versões ficam em [Releases](https://github.com/CaioRods/Excel-AW/releases), com o arquivo `Excel-AW-x64.msi`.

## 📜 Créditos e licença

- **Edição AW** (marca, modelo de conferência, empacotamento e distribuição): [Caio Victor Rodrigues](https://github.com/CaioRods)
- **Base**: [GridCraft](https://github.com/storytold/gridcraft), © 2026 ArtCraft Team e colaboradores do GridCraft
- Licença **MIT ou Apache-2.0**, à sua escolha: [LICENSE-MIT](LICENSE-MIT) · [LICENSE-APACHE](LICENSE-APACHE) · [NOTICE](NOTICE) · [ATTRIBUTION.md](ATTRIBUTION.md)
- O logotipo da Alimentos Wilson é marca da empresa e não está coberto pela licença do código.

---

<div align="center">

### 👨‍💻 Autor da edição AW

**Adaptado e mantido por [Caio Victor Rodrigues](https://github.com/CaioRods)**
<br>
Estudante de Sistemas de Informação e ADS · CRdevs

<a href="https://github.com/CaioRods"><img src="https://img.shields.io/badge/GitHub-CaioRods-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub de Caio Rodrigues"></a>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=100&section=footer&color=0:050608,35:17191D,70:454A52,100:9EA4AD" alt="">

</div>

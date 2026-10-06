# Visualização de Nuvens de Pontos 3D

Ferramenta interativa para visualização e análise exploratória de **nuvens de pontos 3D**, aplicada à reconstrução de superfícies. Desenvolvida como parte do trabalho de graduação em Matemática Aplicada e Computação Científica (USP).

## 🚀 Tecnologias

- Python 3
- NumPy
- Matplotlib
- Open3D

## 🎯 O que faz

- Leitura e processamento de nuvens de pontos 3D
- Renderização interativa com rotação, zoom e pan
- Análise exploratória de dados espaciais
- Identificação de padrões e estruturas geométricas

## 🧠 Contexto

Nuvens de pontos são conjuntos de dados espaciais usados em áreas como:
- Visão computacional
- Sensoriamento remoto (LiDAR)
- Modelagem 3D e CAD
- Reconstrução de superfícies

Este projeto explora técnicas para **visualizar** e **analisar** esses dados, apoiando etapas posteriores de **reconstrução de superfícies**.

## 📦 Como rodar

```bash
# Clone o repositório
git clone https://github.com/Dani-ela-git/point-cloud-visualization.git
cd point-cloud-visualization

# Crie um ambiente virtual (recomendado)
python -m venv venv
source venv/bin/activate  # Linux/Mac
# ou: venv\Scripts\activate  # Windows

# Instale as dependências
pip install -r requirements.txt
# ou: pip install numpy matplotlib open3d

# Rode o script principal
python main.py

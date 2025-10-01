# 📌 Cheat Sheet — Bootstrap 5

## 🎨 Cores de Fundo e Texto

<div class="bg-primary text-white">Fundo azul</div>
<div class="bg-danger text-light">Fundo vermelho</div>
<div class="text-success">Texto verde</div>

Principais cores:
primary (azul) | secondary (cinza) | success (verde) |
danger (vermelho) | warning (amarelo) | info (ciano) |
light (claro) | dark (escuro)

## 📐 Sistema de Grid (Layout Responsivo)
<div class="container">
  <div class="row">
    <div class="col-12 col-md-6 col-lg-4">Coluna</div>
    <div class="col-12 col-md-6 col-lg-4">Coluna</div>
    <div class="col-12 col-md-6 col-lg-4">Coluna</div>
  </div>
</div>

- col-12 → ocupa toda a largura no celular
- col-md-6 → metade da largura em tablets
- col-lg-4 → 1/3 da largura em telas grandes

## 🔘 Botões
<button class="btn btn-primary">Azul</button>
<button class="btn btn-danger">Vermelho</button>
<button class="btn btn-outline-dark">Contorno escuro</button>

## 🃏 Cards
<div class="card" style="width: 18rem;">
  <img src="img.png" class="card-img-top" alt="...">
  <div class="card-body">
    <h5 class="card-title">Título</h5>
    <p class="card-text">Descrição curta.</p>
    <a href="#" class="btn btn-primary">Ver mais</a>
  </div>
</div>

## 📑 Navbar
<nav class="navbar navbar-dark bg-dark">
  <div class="container">
    <a class="navbar-brand" href="#">Meu Site</a>
  </div>
</nav>

## 📦 Formulários
<form>
  <input type="text" class="form-control mb-2" placeholder="Digite aqui">
  <button class="btn btn-success">Enviar</button>
</form>

## 🪟 Modal
<button class="btn btn-primary" data-bs-toggle="modal" data-bs-target="#meuModal">
  Abrir Modal
</button>

<div class="modal fade" id="meuModal" tabindex="-1">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <h5 class="modal-title">Título do Modal</h5>
        <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
      </div>
      <div class="modal-body">
        Conteúdo aqui!
      </div>
    </div>
  </div>
</div>


### ⚡ Utilitários Rápidos

Centralizar texto → text-center
Espaçamento externo (margin) → m-3 (margem 3)
Espaçamento interno (padding) → p-4 (padding 4)
Negrito → fw-bold
Itálico → fst-italic
Arredondar borda → rounded ou rounded-circle (círculo)

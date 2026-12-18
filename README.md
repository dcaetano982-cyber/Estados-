# Estados-
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Estados do Brasil - IBGE</title>
  <style>
    body { font-family: Arial, sans-serif; max-width: 500px; margin: 40px auto; padding: 0 16px; }
    select { width: 100%; padding: 10px; font-size: 16px; margin-top: 8px; }
    p { margin-top: 16px; color: #333; }
  </style>
</head>
<body>
  <h1>Estados do Brasil (IBGE)</h1>

  <label for="estado">Selecione um estado:</label>
  <select id="estado">
    <option value="">Carregando estados...</option>
  </select>

  <p id="resultado"></p>

  <script>
    const selectEstado = document.getElementById("estado");
    const resultado = document.getElementById("resultado");

    async function carregarEstados() {
      try {
        const resposta = await fetch("https://ibge.gov.br");
        const estados = await resposta.json();

        selectEstado.innerHTML = '<option value="">Escolha um estado...</option>';

        estados.forEach((uf) => {
          const option = document.createElement("option");
          option.value = uf.sigla;
          option.textContent = `${uf.nome} (${uf.sigla})`;
          selectEstado.appendChild(option);
        });
      } catch (erro) {
        selectEstado.innerHTML = '<option value="">Erro ao carregar estados</option>';
      }
    }

    selectEstado.addEventListener("change", (e) => {
      const sigla = e.target.value;
      const nome = e.target.options[e.target.selectedIndex].text;
      resultado.textContent = sigla ? `Selecionado: ${nome}` : "";
    });

    carregarEstados();
  </script>
</body>
</html>

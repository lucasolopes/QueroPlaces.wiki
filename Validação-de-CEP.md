<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Validação de CEP no QueroPlaces</h1>
<h2>Introdução</h2>
<p>A validação de CEP é um processo crítico no QueroPlaces, baseado nas regras oficiais dos Correios.</p>
<h2>Regras de Validação</h2>
<h3>Formato Básico</h3>
<ul>
<li>8 dígitos numéricos</li>
<li>Sem caracteres especiais</li>
<li>Formato: XXXXX-XXX ou XXXXXXXX</li>
</ul>
<h3>Tipos de CEP</h3>
<h4>Categorias Principais</h4>
<ol>
<li><strong>Localidade</strong></li>
<li><strong>Logradouro</strong></li>
<li><strong>Grande Usuário</strong></li>
<li><strong>Unidade Operacional</strong></li>
<li><strong>Caixa Postal Comunitária</strong></li>
</ol>
<h3>Regras de Sufixo</h3>

Range de Sufixo | Tipo de CEP
-- | --
900-959 | Grande Usuário
970-989, 999 | Unidade Operacional
990-998 | Caixa Postal Comunitária


<h2>Processo de Validação</h2>
<h3>Etapas</h3>
<ol>
<li>Normalização do CEP</li>
<li>Verificação de formato</li>
<li>Consulta em múltiplas tabelas</li>
<li>Validação de faixas especiais</li>
</ol>
<h3>Código de Exemplo</h3>
<pre><code class="language-csharp">public async Task&lt;ValidacaoCEPDTO&gt; ValidarCEP(string cep)
{
    // Normalização
    cep = cep.Replace("-", "").Trim();

    // Validação de formato
    if (!FormatoValido(cep)) 
        return new ValidacaoCEPDTO { Valido = false };

    // Verificação em tabelas
    var resultado = await _cepRepository.Validar(cep);

    return new ValidacaoCEPDTO 
    { 
        Valido = resultado != null,
        TipoCEP = resultado?.Tipo
    };
}
</code></pre>
<h2>Fontes de Dados</h2>
<h3>Bases Consultadas</h3>
<ul>
<li>Localidades</li>
<li>Logradouros</li>
<li>Grandes Usuários</li>
<li>Unidades Operacionais</li>
<li>Caixas Postais</li>
<li>Faixas de CEP</li>
</ul>
<h2>Considerações Especiais</h2>
<h3>Particularidades</h3>
<ul>
<li>CEPs de áreas rurais</li>
<li>Localidades sem distribuição postal</li>
<li>Mudanças frequentes na base</li>
</ul>
<h2>Performance e Otimização</h2>
<ul>
<li>Cache distribuído</li>
<li>Indexação eficiente</li>
<li>Consultas otimizadas</li>
<li>Processamento em memória</li>
</ul>
<h2>Casos de Uso</h2>
<h3>Validação Simples</h3>
<pre><code class="language-csharp">var resultado = await _cepService.Validar("01001000");
// resultado.Valido = true
// resultado.TipoCEP = "LOGRADOURO"
</code></pre>
<h2>Limitações</h2>
<ul>
<li>Dependência da base dos Correios</li>
<li>Possíveis atrasos em atualizações</li>
<li>Variações regionais</li>
</ul>
<h2>Melhorias Futuras</h2>
<ul>
<li>Integração com APIs oficiais</li>
<li>Atualização em tempo real</li>
<li>Suporte a CEPs históricos</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
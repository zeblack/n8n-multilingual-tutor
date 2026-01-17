# n8n Multilingual Tutor

Sistema de tutoria educacional multilíngue com detecção automática de idioma e respostas baseadas em transcrições de aulas.

## 📋 Descrição

Tutor virtual inteligente que responde perguntas de alunos em 3 idiomas (Português, Inglês e Alemão), utilizando exclusivamente o conteúdo de transcrições de aulas como base de conhecimento. Ideal para plataformas educacionais que desejam oferecer suporte automatizado aos estudantes.

## ✨ Funcionalidades

### 🌍 Suporte Multilíngue
- **Português (PT)**: Português brasileiro
- **Inglês (EN)**: Inglês americano
- **Alemão (DE)**: Alemão padrão
- **Detecção Automática**: Identifica idioma da pergunta sem configuração manual

### 🎓 Respostas Educacionais
- **Baseadas em Transcrição**: Usa apenas conteúdo da aula como fonte
- **Formato HTML**: Respostas estruturadas e formatadas
- **Contexto Preservado**: Mantém foco no material didático
- **Verificação de Compreensão**: Inclui perguntas para validar aprendizado

### 🚀 Recursos Avançados
- **Respostas Rápidas**: Saudações processadas sem IA
- **Validação de Entrada**: Verifica qualidade das transcrições
- **Analytics Integrado**: Logs de uso e métricas
- **Fallback Inteligente**: Tratamento de erros em múltiplos idiomas

## 🚀 Requisitos

- n8n instalado (self-hosted ou cloud)
- API Key da OpenAI (GPT-4.1-mini)
- Plataforma educacional com transcrições de aulas

## 📦 Instalação

1. **Importar o Workflow**
   ```bash
   # No n8n, vá em Workflows > Import from File
   # Selecione o arquivo workflow.json
   ```

2. **Configurar Credenciais**
   
   Configure a credencial OpenAI no n8n:
   
   - **OpenAI API**: Para o modelo GPT-4.1-mini

3. **Configurar Webhook**
   
   - Copie a URL do webhook do nó "Webhook"
   - Configure sua plataforma educacional para enviar requisições POST

## 🎯 Como Usar

### Requisição via Webhook

Faça um POST para a URL do webhook com o seguinte JSON:

```json
{
  "message": "Como funciona a fotossíntese?",
  "courseName": "Biologia Básica",
  "lessonName": "Aula 3 - Processos Celulares",
  "transcript_pt": "Transcrição completa da aula em português...",
  "transcript_en": "Full lesson transcript in English...",
  "transcript_de": "Vollständige Unterrichtsabschrift auf Deutsch..."
}
```

### Parâmetros

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `message` | string | ✅ | Pergunta do aluno |
| `courseName` | string | ❌ | Nome do curso |
| `lessonName` | string | ❌ | Nome da aula |
| `transcript_pt` | string | ⚠️ | Transcrição em português |
| `transcript_en` | string | ⚠️ | Transcrição em inglês |
| `transcript_de` | string | ⚠️ | Transcrição em alemão |
| `transcription` | string | ⚠️ | Transcrição universal (fallback) |

⚠️ **Importante**: Forneça pelo menos uma transcrição (específica do idioma ou universal)

### Resposta

O workflow retorna um JSON com a resposta formatada:

```json
{
  "message": "<div class=\"tutor-response\">...</div>",
  "metadata": {
    "idioma": "pt",
    "timestamp": "2026-01-17T15:00:00.000Z",
    "curso": "Biologia Básica",
    "aula": "Aula 3 - Processos Celulares",
    "tipoResposta": "ai_agent"
  }
}
```

## 📊 Fluxo de Processamento

```
Webhook (recebe pergunta)
    ↓
Detectar Idioma e Preparar
    ├─ Detecta idioma (PT/EN/DE)
    ├─ Seleciona transcrição apropriada
    ├─ Valida entrada
    └─ Classifica se é saudação
    ↓
É Saudação?
    ├─ SIM → Resposta rápida
    └─ NÃO → AI Agent Multilíngue
        ↓
        AI Agent (GPT-4.1-mini)
        ├─ Analisa pergunta
        ├─ Consulta transcrição
        └─ Gera resposta em HTML
    ↓
Analytics e Logging
    ↓
Responder ao Webhook
```

## 🌍 Detecção de Idioma

### Algoritmo de Detecção

O sistema analisa múltiplos aspectos da mensagem:

**Português:**
- Palavras: o, a, que, como, quando, porque
- Estruturas: -ção, -mento, gerúndio (-ndo)
- Acentos: á, é, ê, ã, õ, ç

**Inglês:**
- Palavras: the, be, to, of, and, have
- Estruturas: -ing, -tion, contrações (I'm, you're)

**Alemão:**
- Palavras: der, die, das, und, oder
- Estruturas: -ung, -heit, -keit, ge-
- Caracteres: ä, ö, ü, ß

### Sistema de Pontuação

- Palavras comuns: 2 pontos
- Estruturas gramaticais: 3 pontos
- Acentos/caracteres especiais: 1-4 pontos

O idioma com maior pontuação é selecionado.

## 🎨 Formato de Resposta HTML

### Estrutura Padrão

```html
<div class="tutor-response">
  <p class="section-title"><strong>Título da Resposta</strong></p>
  <p>Conteúdo explicativo...</p>
  
  <p class="subsection-title"><strong>Subtítulo</strong></p>
  <ul>
    <li>Ponto importante</li>
    <li>Exemplo da transcrição</li>
  </ul>
  
  <blockquote>
    <p>Citação direta da transcrição</p>
  </blockquote>
  
  <div class="example">
    <p><strong>Exemplo:</strong></p>
    <p>Explicação prática...</p>
  </div>
  
  <div class="verification">
    <p><em>Verificação de compreensão...</em></p>
  </div>
</div>
```

### Tags Permitidas

- `<p>`, `<strong>`, `<em>` - Texto e ênfase
- `<ul>`, `<ol>`, `<li>` - Listas
- `<blockquote>` - Citações
- `<div>` com classes semânticas
- `<code>` - Termos técnicos
- `<br>` - Quebras de linha

⚠️ **Proibido**: Tags `<h1>` a `<h6>`, `<script>`, `<style>`

## ⚙️ Configuração Avançada

### Personalizar System Message

Edite o nó "AI Agent Multilíngue1" para ajustar:
- Tom de voz do tutor
- Estrutura das respostas
- Regras de formatação HTML
- Comportamento por idioma

### Adicionar Novo Idioma

1. No nó "Detectar Idioma e Preparar", adicione padrões:

```javascript
const padroes = {
  // ... idiomas existentes
  fr: {
    palavras: /\b(le|la|les|de|et|un|une|...)\b/gi,
    estruturas: /\b(\w+tion|\w+ment)\b/gi,
    acentos: /[àâéèêëïôùûç]/gi
  }
};
```

2. Atualize o System Message com instruções para o novo idioma

3. Adicione campo `transcript_fr` nos parâmetros

### Ajustar Limites de Transcrição

No código de validação:

```javascript
// Mínimo de 50 caracteres (padrão)
if (transcricaoUsada.trim().length < 50) {
  // Erro
}

// Ajuste conforme necessário
if (transcricaoUsada.trim().length < 100) {
  // Mais rigoroso
}
```

## 🔍 Debug e Logs

O workflow inclui logs detalhados:

```javascript
console.log('=== DETECÇÃO DE IDIOMA ===');
console.log('Pergunta:', pergunta);
console.log('Scores:', scores);
console.log('Idioma:', idiomaDetectado);
console.log('=== DEBUG TRANSCRIÇÕES ===');
console.log('Fonte da transcrição usada:', fonteTranscricao);
```

Monitore execuções no n8n para troubleshooting.

## 🐛 Troubleshooting

### Idioma detectado incorretamente
- Mensagens muito curtas (\<10 palavras) podem ter baixa precisão
- Verifique se padrões do idioma estão completos
- Use mensagens mais longas para melhor detecção

### Erro "Transcrição não encontrada"
- Confirme que pelo menos um campo de transcrição está preenchido
- Verifique se transcrição tem \>50 caracteres
- Use campo `transcription` como fallback universal

### Resposta não está em HTML
- Verifique System Message do AI Agent
- Confirme que instruções de formatação estão claras
- Teste com GPT-4 (mais preciso que 3.5)

### Resposta fora do contexto da aula
- Reforce no System Message para usar APENAS a transcrição
- Adicione exemplos de como citar a transcrição
- Ajuste temperatura do modelo (0.7 é padrão)

## 🔒 Segurança

⚠️ **IMPORTANTE**:

- **Validação de Entrada**: Sempre valide tamanho da pergunta
- **Sanitização HTML**: Não permita tags perigosas nas respostas
- **Rate Limiting**: Implemente limites por usuário
- **Logs**: Monitore uso para detectar abusos

## 🎓 Casos de Uso

### Plataformas EAD
- Suporte 24/7 para alunos
- Redução de carga em tutores humanos
- Respostas consistentes baseadas no conteúdo

### Cursos Online
- Assistente de estudos personalizado
- Revisão de conteúdo interativa
- Suporte multilíngue automático

### Treinamentos Corporativos
- Suporte a funcionários em diferentes idiomas
- Base de conhecimento centralizada
- Analytics de dúvidas frequentes

## 🤝 Contribuindo

Contribuições são bem-vindas! Áreas para melhoria:
- Adicionar mais idiomas
- Melhorar algoritmo de detecção
- Suporte a áudio/vídeo
- Interface de chat

## 📄 Licença

MIT License - veja o arquivo LICENSE para detalhes.

## 🆘 Suporte

- [Documentação n8n](https://docs.n8n.io/)
- [OpenAI API Docs](https://platform.openai.com/docs/)

---

**Desenvolvido com ❤️ para educação**

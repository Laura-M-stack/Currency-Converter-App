<script lang="ts">
  import Icon from './Icon.svelte';
  import type { UiTexts } from '../i18n';

  type Props = { texts: UiTexts };
  let { texts }: Props = $props();

  const year = new Date().getFullYear();
</script>

<footer class="footer">
  <p>{texts.source}</p>
  <p>
    © {year} <a href="https://laura-moyano-web.pages.dev/?utm_source=demo&amp;utm_medium=pie&amp;utm_campaign=conversor-de-monedas" target="_blank" rel="noopener noreferrer">Laura Moyano</a> ·
    <a href="https://github.com/Laura-M-stack/Currency-Converter-App" target="_blank" rel="noopener noreferrer">
      <Icon name="github" size={14} />
      {texts.sourceCode}
    </a>
  </p>
  <p>
    {texts.flags}:
    <a href="https://openmoji.org" target="_blank" rel="noopener noreferrer">OpenMoji</a>,
    <a href="https://creativecommons.org/licenses/by-sa/4.0/" target="_blank" rel="noopener noreferrer">CC BY-SA 4.0</a>
  </p>
</footer>

<style>
  .footer {
    display: flex;
    flex-direction: column;
    gap: 4px;
    margin-top: auto;
    padding: 24px 20px 32px;
    color: var(--muted);
    font-size: 12px;
    text-align: center;
  }

  p {
    margin: 0;
  }

  a {
    display: inline-flex;
    align-items: center;
    gap: 4px;
    color: inherit;
    text-decoration: underline;
    text-underline-offset: 3px;
  }

  a:hover {
    color: var(--text);
  }
</style>

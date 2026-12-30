<script lang="ts">
  import { keyboard_shortcut } from "../keyboard-shortcuts.ts";
  import { router } from "../router.ts";
  import { ledger_data } from "../stores/index.ts";
  import { ledger_title } from "../stores/options.ts";
  import FilterForm from "./FilterForm.svelte";
  import HeaderIcon from "./HeaderIcon.svelte";
  import PageTitle from "./PageTitle.svelte";
  import { has_changes } from "./page-title.ts";

  let other_ledgers = $derived($ledger_data.other_ledgers);
  let dropdown = $derived(other_ledgers.length);
</script>

<header>
  <div class="title-row">
    <HeaderIcon />
    <h1>
      <span class={{ dropdown }}>{$ledger_title}</span><PageTitle />
      {#if dropdown}
        <div class="beancount-files">
          <ul>
            {#each other_ledgers as [name, url] (url)}
              <li>
                <a href={url}>{name}</a>
              </li>
            {/each}
          </ul>
        </div>
      {/if}
    </h1>
    <button
      type="button"
      hidden={!$has_changes}
      class="reload-page"
      {@attach keyboard_shortcut("r")}
      onclick={router.reload}
    >
      &#8635;
    </button>
  </div>
  <span class="spacer"></span>
  <FilterForm />
</header>

<style>
  .title-row {
    display: contents;
  }

  .reload-page {
    color: var(--dark-gray);
    background-color: var(--warning);
  }

  h1 {
    display: inline-block;
    padding: 0.5rem;
    margin: 0;
    overflow: hidden;
    font-size: 16px;
    font-weight: normal;
  }

  a:hover,
  a:link,
  a:visited {
    color: inherit;
  }

  .beancount-files {
    position: absolute;
    z-index: var(--z-index-floating-ui);
    display: none;
    width: 20em;
    margin-top: 0.25em;
    color: var(--link-color);
    background-color: var(--background);
    border: 1px solid var(--border);
    box-shadow: var(--box-shadow-dropdown);
  }

  .beancount-files a {
    display: block;
    padding: 8px 12px 8px 28px;
    cursor: pointer;
  }

  .dropdown::after {
    content: "\00a0▾" / "";
  }

  h1:hover .beancount-files {
    display: block;
  }

  .beancount-files ul {
    max-height: 400px;
    margin-bottom: 0;
    overflow-y: auto;
  }

  .beancount-files a:hover {
    color: var(--background);
    background-color: var(--link-color);
  }

  @media (width <= 767px) {
    .title-row {
      display: flex;
      gap: 0.4em;
      align-items: center;
      width: 100%;
      min-width: 0;
      min-height: 32px;
      padding-left: calc(2 * var(--mobile-button-size, 36px) + 4px);
    }

    .title-row > :global(svg) {
      flex-shrink: 0;
    }

    h1 {
      min-width: 0;
      padding: 0.15rem 0;
      font-size: 15px;
      line-height: 1.3;
    }

    .spacer {
      display: none;
    }
  }
</style>

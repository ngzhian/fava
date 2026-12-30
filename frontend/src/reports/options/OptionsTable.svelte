<script lang="ts">
  import { _ } from "../../i18n.ts";
  import { Sorter, StringColumn } from "../../sort/index.ts";
  import SortHeader from "../../sort/SortHeader.svelte";

  type T = [string, string];
  interface Props {
    options: Record<string, string>;
  }

  let { options }: Props = $props();

  const columns = [
    new StringColumn<T>(_("Key"), (d) => d[0]),
    new StringColumn<T>(_("Value"), (d) => d[1]),
  ] as const;
  let sorter = $state(new Sorter(columns[0], "asc"));

  let options_array = $derived(Object.entries(options));
  let sorted_options = $derived(sorter.sort(options_array));
</script>

<div class="table-wrapper">
  <table>
    <thead>
      <tr>
        {#each columns as column (column)}
          <SortHeader bind:sorter {column} />
        {/each}
      </tr>
    </thead>
    <tbody>
      {#each sorted_options as [key, value] (key)}
        <tr>
          <td>{key}</td>
          <td><pre>{value}</pre></td>
        </tr>
      {/each}
    </tbody>
  </table>
</div>

<style>
  .table-wrapper {
    max-width: 100%;
    overflow-x: auto;
  }

  td:nth-child(1) {
    font-weight: 500;
  }

  @media (width <= 767px) {
    table {
      width: 100%;
      table-layout: fixed;
    }

    table :global(th:first-child) {
      width: 45%;
    }

    td {
      overflow-wrap: break-word;
      white-space: normal;
    }

    td pre {
      overflow-wrap: break-word;
      white-space: pre-wrap;
    }
  }
</style>

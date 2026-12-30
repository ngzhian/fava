<script lang="ts">
  import type { Event } from "../../entries/index.ts";
  import { _ } from "../../i18n.ts";
  import { DateColumn, Sorter, StringColumn } from "../../sort/index.ts";
  import SortHeader from "../../sort/SortHeader.svelte";

  interface Props {
    events: Event[];
  }

  let { events }: Props = $props();

  const columns = [
    new DateColumn<Event>(_("Date")),
    new StringColumn<Event>(_("Description"), (d) => d.description),
  ] as const;
  let sorter = $state(new Sorter(columns[0], "desc"));

  let sorted_events = $derived(sorter.sort(events));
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
      {#each sorted_events as event (event)}
        <tr>
          <td>{event.date}</td>
          <td>{event.description}</td>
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

  @media (width <= 767px) {
    table {
      width: 100%;
    }

    td:nth-child(2) {
      overflow-wrap: break-word;
      white-space: normal;
    }
  }
</style>

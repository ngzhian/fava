<script lang="ts">
  import { attach_editor } from "../../codemirror/dom.ts";
  import type { CodemirrorBql } from "../../codemirror/types.ts";
  import { _ } from "../../i18n.ts";
  import { keyboard_shortcut } from "../../keyboard-shortcuts.ts";

  interface Props {
    value: string;
    submit: () => void;
    codemirror_bql: CodemirrorBql;
  }

  let { value = $bindable(), submit, codemirror_bql }: Props = $props();

  // svelte-ignore state_referenced_locally
  const editor = codemirror_bql.init_query_editor(
    value,
    (state) => {
      value = state.sliceDoc();
    },
    _("…enter a BQL query. 'help' to list available commands."),
    () => submit,
  );

  $effect(() => {
    if (value !== editor.state.sliceDoc()) {
      editor.dispatch(codemirror_bql.replace_contents(editor.state, value));
    }
  });
</script>

<form
  onsubmit={(event) => {
    event.preventDefault();
    submit();
  }}
>
  <div {@attach attach_editor(editor)}></div>
  <button type="submit" {@attach keyboard_shortcut("Control+Enter")}>
    {_("Submit")}
  </button>
</form>

<style>
  form {
    display: flex;
    align-items: center;
    padding-bottom: 1em;
  }

  button {
    margin: 0;
  }

  div {
    flex: 1 1 0;
    width: auto;
    min-width: 0;
    height: auto;
    margin-right: 0.5em;
    font-size: 16px;
    border: 1px solid var(--border);
  }

  form :global(.cm-editor) {
    width: 100%;
  }

  @media (width <= 767px) {
    form {
      flex-direction: column;
      gap: 0.5em;
      align-items: stretch;
    }

    div {
      flex: auto;
      width: 100%;
      margin-right: 0;
    }

    button {
      align-self: flex-end;
    }
  }
</style>

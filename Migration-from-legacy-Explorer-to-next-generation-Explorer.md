nFlow version 8 deprecated [nflow-explorer](https://github.com/NitorCreations/nflow/tree/master/nflow-explorer) in favor of [nflow-explorer-ng](https://github.com/NitorCreations/nflow/tree/master/nflow-explorer-ng). If you use nFlow 8, you can continue using the legacy Explorer without any actions, but it's already recommended to migrate to the next generation Explorer now.

In nFlow version 9, legacy Explorer was removed, and `nflow-explorer-ng` was renamed to `nflow-explorer`. When you start using nFlow version 9, you must migrate to the next generation Explorer.

## Checklist

1. nFlow version 8 only: [nflow-explorer-ng](https://github.com/NitorCreations/nflow/tree/master/nflow-explorer-ng) is deployed the same way as [nflow-explorer](https://github.com/NitorCreations/nflow/tree/master/nflow-explorer), so you need to change the dependency name from `nflow-explorer` to `nflow-explorer-ng` and use nFlow version 8. Note that `nflow-explorer-ng` works also with nFlow 7.4.0 API, if you cannot migrate the backend to nFlow 8 for some reason.

2. Check that your nFlow Explorer `config.js` is compatible with the configuration options of the next generation Explorer [`config.js`](https://github.com/NitorCreations/nflow/blob/master/nflow-explorer/public/config.js). The overall Explorer configuration options are documented [here](https://github.com/NitorCreations/nflow/wiki/Explorer-Configuration). Backwards incompatible changes are listed the in the following table.

3. Note that the Config object in `config.js` is now defined as `new function()` instead of `function()`: `var Config = new function() {`

<table>
  <tr>
    <th>Legacy Explorer</th>
    <th>Next generation Explorer</th>
  </tr>
  <tr>
    <td>
      <code>nflowUrl</code>, <code>nflowApiDocs</code> and <code>withCredentials</code> define nFlow REST API location, and if browser credentials (if any) are sent to the API services
    </td>
    <td>
      <code>nflowEndpoints</code> array defines nFlow REST API location, even if you have only one API, and credentials are sent to API services by default
    </td>
  </tr>
  <tr>
    <td>
      <code>adal</code> property defines you Azure AD authentication options
    </td>
    <td>
      Azure AD authentication is not supported. Open Github issue if you need it.
    </td>
  </tr>
  <tr>
    <td>
      <code>radiator</code> property defines how often Explorer polls for updates from the API (e.g. workflow instance refresh, radiator), and how many polled objects are held in browser memory
    </td>
    <td>
      <code>refreshSeconds</code> property defines how often Explorer polls for updates from the API (e.g workflow instance refresh), only the most recent polled object is held in browser memory so <code>radiator.maxHistorySize</code> is removed
    </td>
  </tr>
  <tr>
    <td>
      <code>queryArchive</code> property defines if the workflow instances are queried also from archive tables
    </td>
    <td>
      <code>queryArchive</code> property is not supported, but will be implemented in future.
    </td>
  </tr>
  <tr>
    <td>
      <code>searchResultColumns</code> property defines which columns are rendered in workflow instance search result table, and you can add workflow instance state variables as columns
    </td>
    <td>
      All columns in workflow instance search result table are rendered/available, but most of them hidden by default. If user makes them visible, the setting is persisted in browser <code>localstorage</code>. If you define a (by default) hidden column in <code>searchResultColumns</code>, it will become visible by default. As earlier, you can also add workflow instance state variables as columns.
    </td>
  </tr>
  <tr>
    <td>
      <code>hideFooter</code> property enables you to hide the footer
    </td>
    <td>
      There is no footer in <code>nflow-explorer-ng</code>
    </td>
  </tr>
</table>
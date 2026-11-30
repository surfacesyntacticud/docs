---
title: POS for affixes
---

In the UD and SUD frameworks, every token is expected to possess a `upos`.
Several strategies can be adopted to accommodate this requirement.
We recommend adhering to the UD conventions and leveraging the POS tags designated for full words.
Setting upos=X for all affixes is one alternative.
In the Beja morph-based treebank, we adopted a different upos from X when a full word with a similar syntactic function to the morpheme exists.
For example, a nominalizer paired with a verb root is labeled as `SCONJ`, since a verb combined with a subordinating conjunction exhibits noun phrase-like behavior.

See the table below for a proposition: `upos` of derivational affixes according to the `upos` of the root and the derivative.

<style>
  table {
    border-collapse: collapse;
    text-align: center;
  }

  th,
  td {
    padding: 0.4em 0.8em;
    text-align: center;
  }

  th:first-child,
  th:last-child,
  td:first-child,
  td:last-child
	{
    border-right: 1px solid;
  }

  thead tr:first-child th:last-child {
    border-left: 1px solid;
    border-right: 1px solid;
  }

  thead tr:last-child {
    border-bottom: 1px solid;
  }

  tbody tr:last-child {
    border-bottom: 1px solid;
  }
</style>

<table>
  <thead>
    <tr>
      <th rowspan="2" scope="col">Root</th>
      <th colspan="4" scope="colgroup">DerPos</th>
    </tr>
    <tr>
      <th scope="col" style="border-right: 0">VERB</th>
      <th scope="col">NOUN</th>
      <th scope="col">ADJ</th>
      <th scope="col">ADV</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">VERB</th>
      <td>AUX</td>
      <td>SCONJ</td>
      <td>SCONJ</td>
      <td>SCONJ</td>
    </tr>
    <tr>
      <th scope="row">NOUN</th>
      <td>AUX</td>
      <td>X</td>
      <td>ADP</td>
      <td>ADP</td>
    </tr>
    <tr>
      <th scope="row">ADJ</th>
      <td>AUX</td>
      <td>X</td>
      <td>X</td>
      <td>X</td>
    </tr>
    <tr>
      <th scope="row">ADV</th>
      <td>AUX</td>
      <td>X</td>
      <td>X</td>
      <td>X</td>
    </tr>
  </tbody>
</table>

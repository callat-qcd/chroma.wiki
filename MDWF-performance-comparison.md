# testing the performance of the new support through Chroma of QUDA's various MDWF solvers.

We report on performance test using the `a15m135XL` ensemble with 2 Summit nodes with `-geom 1 1 3 4`.

The time is reported in seconds and the performance is reported in GFlops.

The times reported here do not account for the need for a tighter tolerance with the EES solver, but are from a fixed request of `1.e-7`.

<table>
<tr>
<td colspan="3">OOA Prec</td>
<td colspan="3">EES</td>
<td colspan="3">OOS</td>
<td colspan="3">OOA</td>
<td colspan="3">EEA</td>
</tr>

<tr>
<td>Iter.</td> <td>time</td> <td>Perf.</td>
<td>Iter.</td> <td>time</td> <td>Perf.</td>
<td>Iter.</td> <td>time</td> <td>Perf.</td>
<td>Iter.</td> <td>time</td> <td>Perf.</td>
<td>Iter.</td> <td>time</td> <td>Perf.</td>
</tr>

<tr>
<td>11772</td> <td>674.6</td> <td>20098</td>
<td>8409</td> <td>494.8</td> <td>29074</td>
<td></td> <td></td> <td></td>
<td></td> <td></td> <td></td>
</tr>

<tr>
<td>12783</td> <td>703.5</td> <td>20924</td>
<td>9500</td> <td>553.9</td> <td>29340</td>
<td></td> <td></td> <td></td>
<td></td> <td></td> <td></td>
</tr>

<tr>
<td>11897</td> <td>649.8</td> <td>21084</td>
<td>8887</td> <td>537.9</td> <td>28263</td>
<td></td> <td></td> <td></td>
<td></td> <td></td> <td></td>
</tr>

<tr>
<td>12386</td> <td>675.4</td> <td>21118</td>
<td>9814</td> <td>584.4</td> <td>28730</td>
<td></td> <td></td> <td></td>
<td></td> <td></td> <td></td>
</tr>

<tr>
<td>11466</td> <td>625.8</td> <td>21099</td>
<td>8588</td> <td>507.3</td> <td>28961</td>
<td></td> <td></td> <td></td>
<td></td> <td></td> <td></td>
</tr>

<tr>
<td>12608</td> <td>686.0</td> <td>21163</td>
<td>9625</td> <td>564.9</td> <td>29152</td>
<td></td> <td></td> <td></td>
<td></td> <td></td> <td></td>
</tr>

<tr>
<td></td> <td>4656.3</td> <td></td>
<td></td> <td>3739.1</td> <td></td>
<td></td> <td></td> <td></td>
<td></td> <td></td> <td></td>
</tr>

</table>
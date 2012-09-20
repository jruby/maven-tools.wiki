# version conversions #

mapping from rubygems like versions to maven version ranges. the maven version ranges uses following interval:

* **(** is start boundary excluding the boundery
* **[** is start boundary including the boundery
* **)** is end boundary excluding the boundery
* **]** is end boundary including the boundery

the conversion leaves maven version ranges as they are, i.e. the conversion is idempotent.

<table>
  <tr>
   <td>ruby</td><td>maven</td>
  </tr>
  <tr>
    <td>-- empty --</td><td>[0,)</td>
  </tr>
  <tr>
    <td>!2.3.4</td><td>(2.3.4,)</td>
  </tr>
  <tr>
    <td>=2.3.4</td><td>[2.3.4,2.3.4.0.0.0.0.1)</td>
  </tr>
  <tr>
    <td>~>1.8.2</td><td>[1.8.2,1.8.99999]</td>
  </tr>
  <tr>
    <td>~>1.8</td><td>[1.8,1.99999]</td>
  </tr>
  <tr>
    <td>>1.2</td><td>(1.2,)</td>
  </tr>
  <tr>
    <td>&lt;1.2</td><td>[0,1.2)</td>
  </tr>
  <tr>
    <td>>=1.2</td><td>[1.2,)</td>
  </tr>
  <tr>
    <td>&lt;=1.2</td><td>[0,1.2]</td>
  </tr>
  <tr>
    <td>>=1.2, &lt;2.0</td><td>[1.2,2.0)</td>
  </tr>
  <tr>
    <td>>=1.2, &lt;=2.0</td><td>[1.2,2.0]</td>
  </tr>
  <tr>
    <td>>1.2, &lt;2.0</td><td>(1.2,2.0)</td>
  </tr>
  <tr>
    <td>>1.2, &lt;=2.0</td><td>(1.2,2.0]</td>
  </tr>
</table>

**Important** a version without operator like **1.2.3** will be a maven version, i.e. **not** a maven version range.
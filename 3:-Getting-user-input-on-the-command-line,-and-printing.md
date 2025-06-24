Terminal I/O in PRSE uses the following syntax:
```
use "io"

func main() {
    print("Enter a number? ");
    let a_number: int = 0;
    get_input(a_number);
    println("That's " + a_number$string);
}
```

## Terminal input
<table>
<tr>
    <th>Function</th>
    <td><code>get_input()</code></td>
</tr>
<tr>
    <th>Usage</th>
    <td><code>get_input(variable, ...);</code>, Where <code>...</code> indicates 0 or more additional variables. Variables passed to this call may be of any primitive type.</td>
</tr>
</table>

## Terminal output
<table>
<tr>
    <th>Function</th>
    <td><code>print();</code><code>println();</code></td>
</tr>
<tr>
    <th>Usage</th>
    <td><code>print(...);</code>, <code>println(...);</code>, Where <code>...</code> indicates 1 or more strings or variables. You may also specify raw data.</td>
</tr>
</table>
`bdru`

```bash
#! /bin/bash

mvn clean package -P dist,skip-static-checks,skip-tests -Dmaven.javadoc.skip=true -T1.0C $*

```

`cks`

```bash
#! /bin/bash

mvn checkstyle:checkstyle -nsu $*
```

Calcite error format:

```text
From line 2, column 95 to line 2, column 123: <msg>
```
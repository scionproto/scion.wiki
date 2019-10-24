# Known CI failures

- **sig_failover_acceptance**:
  - **frequency**: occasionally
  - **issues**: [3125](../issues/3125), [1390](../issues/1390)
  - **summary**: SIG has only one path when the local BR is shutdown.
    Path manager and sciond also have one path cached and will only fetch 
    after the query interval because they do not see any revocation.
  - **quick refute**: Both SIGs have two disjoint paths. 

- **e2e_integration**:
  - **frequency**: very infrequent
  - **issues**: [3050](../issues/3050)
  - **summary**: The BR hangs if it receives a non-recoverable error.
    It usually is `err="write udp 127.0.0.40:50000: sendmmsg: operation not permitted"`
  - **quick refute**: `grep -Ril "sendmmsg: operation not permitted" logs` returns no result

- ** periodic unit-tests failing
  - **frequency**: tbd
  - **issues**: [3267](../issues/3267)
  - **summary**: Just timeout
  - **quick refute**: 

  
# Known CI failures

- **sig_failover_acceptance**:
  - **frequency**: occasionally
  - **issues**: [3125](../issues/3125), [1390](../issues/1390)
  - **summary**: SIG has only one path when the local BR is shutdown.
    Path manager and sciond also have one path cached and will only fetch 
    after the query interval because they do not see any revocation.

- **e2e_integration**:
  - **frequency**: very infrequent
  - **issues**: [3125](../issues/3125), [1390](../issues/1390)
  - **summary**: SIG has only one path when the local BR is shutdown.
    Path manager and sciond also have one path cached and will only fetch 
    after the query interval because they do not see any revocation.
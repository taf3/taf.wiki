## Directory structure of TAF
The current implementation of the testing framework has the following directory structure (only high-level directories are shown):
```
   + taf-repo
      + docs
      + reporting
      + taf
        - plugins
        - testlib
      + tests
      + unittests
      + utils
```
Directory **"docs"** contains documentation generated using doxygen and docutils tools, which are described later.

Directory **"plugins"** contains TAF related plugins wich extends py.test and TAF testlib functionality and could be enabled/disabled for particular tests ot group of tests.

Directory **"testlib"** contains common functionality for the majority of tests, platform-specific libraries and various helper functions, described in System Architecture.

Directory **"unittests"** contains TAF unittests and TAF functional tests.

## TAF features overview 

**Support for:**
  1. Cross-connection solutions (Vlab, static links)
  2. Traffic generators (Ixia, TRex)
  3. Switches (ONS, ONPSS, Simulated)
  4. OVS controllers (OFTest, Floodlight)
  5. Power boards (APC)
  6. Terminal servers

**Integration with:**
  1. Test Case Management Systems (Jira, SynapseRT)
  2. Defect Trackers (Jira)

> This section will describes information about all available features of TAF for e.g.:
***

> ###  TAF ‘devices’
> ### TAF ‘commons’
> ### TAF ‘UIs’
> ### TAF ‘helpers’


## TAF plugins

> This section will describes information about all available plugins of TAF for e.g.:
***

> ### "plugins.pytest_reportingserver"
> ### "plugins.pytest_returns"
> ### "plugins.pytest_syslog"
> ### "plugins.pytest_pidchecker"
> ### "plugins.pytest_caselogger"
> ### "plugins.pytest_multiple_run"
> ### "plugins.pytest_start_from_case"
> ### "plugins.pytest_smartrerun"
> ### "plugins.pytest_heat_checker"
> ### "plugins.pytest_onsenv"
> ### "plugins.pytest_skip_filter"
> ### "plugins.pytest_loganalyzer"



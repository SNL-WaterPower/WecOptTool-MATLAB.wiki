These are the current rules for code submission and acceptance for the development team. These rules are subject to change depending on the will of the programmers.

1. Development follows a [trunk based development](https://trunkbaseddevelopment.com/) paradigm. No new development branches are to be made in the main repository.
1. Updates (beyond very minor changes) should never be made directly to the main repository.
1. All updates should be submitted via pull request.
1. All pull requests should be reviewed by a member of the development team prior to merging.
1. All pull requests should contain a copy of the results of the test suite (`test_results.pdf`) in the description
1. Please check that all new files contain the GPL header
1. If `examples\RM3\optimization.m` has been modified, please check that the content / line numbers in `docs\user\optimization.rst` are still valid
1. Merging can only be done after sign off from the reviewer, and no *major* additions should be made to the code before merging without additional review.
1. To conform with trunk based development, merges should be made using the "Squash and Merge" or "Rebase and Merge" options, only.
1. When squashing and merging, please edit the automatically generated commit message to succinctly capture the most pertinent changes.
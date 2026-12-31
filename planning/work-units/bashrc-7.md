# Retire unused coding-agent shell integrations

Owning issue: <https://github.com/francip/bashrc/issues/7>.

Remove the retired launchers, installation and inventory entries, startup
configuration, statuslines, and Windows Terminal profile. Preserve the
user-configured npm exclusion list and the shared shell update paths.

Validate Bash and Zsh syntax, run the existing Node update, Rust environment,
and tmux suites, and scan the repository for remaining integration references.

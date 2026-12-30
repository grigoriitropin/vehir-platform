VEHIR INSTALL
=============

Read this entire guide before doing anything. Every step assumes you
know what comes after it. If you skip ahead and something breaks,
start over from the top.

Before starting, check for files or directories that would conflict with
the paths used below. Do not overwrite or merge existing content without
the user's approval.

The release archive is not a binary-only distribution. It contains the
complete source tree together with the native artifacts needed to
bootstrap that exact generation. The source is available under
`generations/N/sources/` before any Vehir component is started. The same
source tree is mirrored in the repository under `sources-N/` for
inspection without downloading the archive. The release tarball remains
the authoritative copy — the repo mirror may lag.

1. CHOOSE THE VEHIR STORE ROOT

   Ask the user where the Vehir store should be installed. Recommend the
   default:

       ~/.address-objects-using-content-hashes

   If they choose a different directory, use that path throughout the
   following steps.

   Always convert the chosen path to an absolute form before using it in
   any configuration file. If the user gives a path with ~ (tilde),
   resolve it to the actual home directory path first.

   mkdir -p <chosen-location>


2. DOWNLOAD AND EXTRACT

   Choose a published generation from the releases page. Throughout this
   guide, replace `N` with that generation number.

   Download N.tar.gz from the releases page:
   https://github.com/grigoriitropin/vehir-platform/releases

   Extract the entire archive directly into the store root, stripping the
   top-level `N/` directory:

   tar -xzf ~/N.tar.gz --strip-components=1 -C <chosen-location>

   Keep all extracted directories (`generations/N/`, `objects/`,
   `source-objects/`, and `database-pool/`) in `<chosen-location>` —
   omitting any of them (such as `database-pool/`) will break startup.


3. CREATE current SYMLINK

   ln -sfn generations/N <chosen-location>/current

   The store root layout is now:

       <INSTALL_ROOT>/
       ├── current -> generations/N
       ├── generations/
       │   └── N/
       ├── objects/
       ├── source-objects/
       └── database-pool/

   `current` must be inside `<INSTALL_ROOT>`. It is the stable entry point
   to the active generation: the service refers to `<INSTALL_ROOT>/current/...`
   rather than a numbered generation. Generations are immutable and
   reconciliation may promote a later one.
   `current` is the atomic selector for the active known-good generation.
   Do not point services directly at `generations/N` and do not place
   `current` outside the store root.


4. SYSTEMD SERVICE

   Check whether `~/.config/systemd/user/` exists. If it does not, create it.
   Do not modify any existing files in that directory.

   Place at ~/.config/systemd/user/vehir-kernel.service :

   [Unit]
   Description=Vehir kernel host-boot seed (firmware launcher; auto-restart on crash)
   After=network.target

   [Service]
   Type=simple
   ExecStart=<chosen-location>/current/libexec/execute-compact-binary-originating-matching-manifest '{"config":"@/current/etc/boot-launch.json"}'
   Restart=always
   RestartSec=2

   [Install]
   WantedBy=default.target

   Then:

   systemctl --user daemon-reload
   systemctl --user enable --now vehir-kernel
   systemctl --user status vehir-kernel

   Journal verbosity is configured in
   `<chosen-location>/current/etc/journal.json` (`{"verbosity": 0..5}`,
   default `2`; `0` disables normal entries). Changes take effect on
   the next write without restarting the service.


5. MCP INTEGRATION

   The MCP server listens on 127.0.0.1, port configured in
   <chosen-location>/current/etc/mcp/listen.json
   (default: 8765 = edge_port_hi*256 + edge_port_lo = 34*256 + 61).

   All Vehir capabilities are exposed as a single MCP tool (`shell`) over
   Streamable HTTP at `http://127.0.0.1:<port>/`.

   -- Authentication --

   Every HTTP request requires a Bearer token header:

       Authorization: Bearer <token>

   On first start of `vehir-kernel`, the MCP server automatically generates
   this token at:

       <chosen-location>/secrets/mcp-access-token

   (mode 0600 inside a 0700 directory). Read this file to configure your
   agent's MCP HTTP headers, and do not print the token to logs or share it.

   -- Client configuration --

   Configure Vehir as an HTTP MCP server using your agent client's own
   configuration format, pointing to `http://127.0.0.1:<port>/` with the
   `Authorization: Bearer <token>` header.

   Preserve unrelated MCP servers, permissions, settings, and
   project-specific rules. Merge only the Vehir-related entries after
   reading the existing configuration and creating a backup. Do not apply
   lockdown before verifying the initial MCP connection.

   -- Setup flow --

   Use this sequence regardless of which agent client you use:

   1. Check for existing config files at the relevant locations.
   2. Ask the user which scope to use, whether to apply lockdown, and how
      to merge if a config already exists. Recommend per-project or local
      scope for evaluation and testing. Recommend global scope only for
      long-term Vehir-only use.

      Lockdown is recommended for safe autonomous Vehir work, but remains
      optional. It prevents the agent from using its built-in filesystem,
      editing, search, and shell tools to bypass Vehir's capability
      boundary. This protects the content-addressed store and active
      generation from direct changes, accidental writes, manual generation
      switching, and other actions that bypass reconciliation and its
      verification gates.

      With lockdown enabled, the agent continues to work through the
      Vehir MCP tool. The restriction applies only to the agent client's
      built-in tools. It does not change Linux permissions, prevent the
      user from using their shell, or make the user's configuration
      permanently read-only. Record the user's choice, but do not apply
      lockdown yet.
   3. Create a backup of every configuration file that will be changed.
      Show the exact Vehir-related merge and obtain the user's confirmation
      before writing it.
   4. Connect the MCP server using a no-lockdown configuration. Do not apply
      lockdown before MCP — the agent needs MCP access to continue.
   5. Ask the user to restart the agent so the MCP connection takes
      effect.
   6. After restart, verify the MCP connection works. Call the Vehir
      `shell` tool with:

      {"request": {"tool": "render-public-capability-catalog-entry-details", "operation": "list"}}

      It must return the list of available capabilities. If it does not,
      stop and fix the connection before continuing.
   7. Once the MCP connection works, delete the downloaded archive:

      rm ~/N.tar.gz

      It has served its purpose and can always be downloaded again from
      the releases page. Do this before lockdown, while the agent still
      has its ordinary host-side file access.
   8. Recommend adding a persistent instruction for the agent. Ask the user
      which instruction file and scope to use, such as `AGENTS.md`,
      `CLAUDE.md`, or the client's equivalent. The instruction should say:

      Interact with the Vehir store at `<chosen-location>` only through
      the Vehir MCP `shell` tool — do not modify files under the store
      directly. Discover available capabilities and their request
      contracts at runtime via `render-public-capability-catalog-entry-details`.

   9. If the user requested it, apply the permission lockdown and
      pre-approve the Vehir MCP tool so it runs without prompting.
   10. Ask the user to restart the agent again so the persistent instruction
      and permission lockdown take effect.
   11. After restart, call `render-public-capability-catalog-entry-details`
       (`operation: "list"`) through `shell` again. If it fails, stop
       and ask the user to restore the backed-up client configuration or
       remove only the Vehir lockdown rules. Do not bypass the restriction
       through another host-side tool.


6. IF SOMETHING GOES WRONG

   If the installation fails partway through, do not leave the system
   in a half-configured state.

   Stop and disable the service if it was started:

   systemctl --user stop vehir-kernel
   systemctl --user disable vehir-kernel

   Remove the service file:

   rm ~/.config/systemd/user/vehir-kernel.service
   systemctl --user daemon-reload

   Do not remove the install location automatically. Report the failure and
   ask the user whether the files created during this installation attempt
   should be removed.

   Fix the problem that caused the failure, then start over from step 1.

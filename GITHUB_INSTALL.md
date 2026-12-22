# Publish and install

1. Create a GitHub repository, for example `dsh-project-compactor`.
2. Copy the contents of this directory to the repository root. Keep `package.json` and `cordis.patch.yml` at that root.
3. Commit and push the files. For public installation, make the repository public; private repositories require Git access configured on each computer.
4. On the other computer, install from the repository URL using DSH's plugin manager (Plugins → Add plugin) or the DSH CLI package manager:

```text
https://github.com/YOUR_GITHUB_NAME/dsh-project-compactor.git
```

Replace `YOUR_GITHUB_NAME` with the GitHub account or organization. The GitHub URL is an install spec, not a registry package name. Keep `package.json`'s package name `@local/dsh-project-compactor` as the bundle identity.

## Updates

Push changes to GitHub, then use the plugin manager's update/reinstall flow for the installed Git bundle. Pinning the Git dependency to a full commit makes installations reproducible; publish a GitHub Release/tag for human-friendly release points.

## Verify

Confirm that the Plugin Manager reports an installed bundle and that its entry is active. If the repository is installed from a subdirectory, point the Git spec at that package subdirectory using the package-manager's supported Git selector syntax.

The bundle uses the DSH filesystem service. It moves selected top-level project files into `.dsh` and does not create symlinks.

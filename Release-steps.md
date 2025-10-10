1. Add entry to CHANGELOG
2. `git tag -a v3.0.1 -m "Release v3.0.1" && git push --tags`
3. Create a new release with the pushed tag: https://github.com/kyl191/ansible-role-openvpn/releases/new
4. Go to https://galaxy.ansible.com/ui/standalone/roles/kyl191/openvpn/ and import a new release
5. Make sure the new tag shows up in https://galaxy.ansible.com/ui/standalone/roles/kyl191/openvpn/import_log/

## Through the UI
This only replaces step 2 & 3, other steps must be done.
1. Draft a new release: https://github.com/kyl191/ansible-role-openvpn/releases/new
2. Type in new tag, select "Create new tag on publish", target the master branch
3. Copy CHANGELOG contents
4. Publish the release, tag will get created automatically
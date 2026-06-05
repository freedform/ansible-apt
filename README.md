# apt

Manages apt repositories and GPG signing keys on Ubuntu/Debian systems

## Table of contents

- [Requirements](#requirements)
- [Default Variables](#default-variables)
  - [apt_actions](#apt_actions)
  - [apt_keys](#apt_keys)
  - [apt_repos](#apt_repos)
- [Dependencies](#dependencies)
- [License](#license)
- [Author](#author)

---

## Requirements

- Minimum Ansible version: `2.20`

## Default Variables

### apt_actions

List of actions the role does, accepts one or more actions.
Use comma without spaces as a delimiter for multiple actions.

**_Required:_** `true`<br />
**_Type:_** String<br />

#### Example usage

```YAML
  apt_actions: deploy_key
  apt_actions: deploy_key,deploy_repo
```

### apt_keys

List of GPG keys to download into /etc/apt/keyrings/

**_Required:_** `true`<br />
**_Type:_** List<br />

#### Example usage

```YAML
  apt_keys:
    - name: grafana
      url: https://apt.grafana.com/gpg.key
    - name: docker
      url: https://download.docker.com/linux/ubuntu/gpg
    - name: old-key
      state: absent
```

### apt_repos

List of apt repositories to add to /etc/apt/sources.list.d/

**_Required:_** `true`<br />
**_Type:_** List<br />

#### Example usage

```YAML
  apt_repos:
    - filename: grafana
      url: https://apt.grafana.com
      suite: stable
      components: main
      key_name: grafana
    - filename: docker
      url: https://download.docker.com/linux/ubuntu
      suite: "{{ ansible_distribution_release }}"
      components: stable
      key_name: docker
      arch: amd64
    - filename: old-repo
      url: https://old.example.com/ubuntu
      suite: focal
      components: main
      state: absent
```

## Dependencies

None.

## License

MIT

## Author

freedform

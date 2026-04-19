# Yandex Cloud ELK Collection

## Description
This collection contains a custom Ansible module

## Included content

### Module: my_own_module

Creates a file on remote host.

### Parameters:

- path (str) — path to file
- content (str) — file content

## Example usage

```yaml
- hosts: localhost
  tasks:
    - my_own_namespace.yandex_cloud_elk.my_own_module:
        path: /tmp/test.txt
        content: hello

```python
import argparse

def minus_one(x):
  print(int(x) - 1)

def time(x, y):
  print(int(x) * int(y))

def main():
  parser = argparse.ArgumentParser(description='Foo Bar')
  subparsers = parser.add_subparsers(dest='command', help='Commands to run', required=True)

  parser_minus_one = subparsers.add_parser('minusone')
  parser_minus_one.add_argument('x', help='X')
  parser_minus_one.set_defaults(func=minus_one)

  parser_time = subparsers.add_parser('time', help='X times Y')
  parser_time.add_argument('x', help='X')
  parser_time.add_argument('y', help='Y')
  parser_time.set_defaults(func=time)

  args = parser.parse_args()
  args_ = vars(args).copy()
  args_.pop('command', None)
  args_.pop('func', None)
  args.func(**args_)

if __name__ == '__main__':
  main()





import argparse

class Test:
  def __init__(self) -> None:
    pass

  def foo(self, args):
    print("foo")

  def bar(self, args):
    print("bar {}".format(args.context))

def main():
  test = Test()

  parser = argparse.ArgumentParser(description='Foo Bar')
  subparsers = parser.add_subparsers(dest='command', help='Commands to run', required=True)

  foo = subparsers.add_parser('foo', help='foo some Foos')
  foo.set_defaults(func=test.foo)

  bar = subparsers.add_parser('bar', help='bar some Bars')
  bar.add_argument('context', help='context for bar')
  bar.set_defaults(func=test.bar)

  args = parser.parse_args()
  args.func(args)

if __name__ == '__main__':
  main()
```


```bash
  spec:
        serviceAccountName: ${SERVICE_ACCOUNT}
        containers:
        - name: github-hooks-controller
          image: ${IMAGE}

When the pod is started, a token for the service account is placed into the filesystem tree of each container in that pod, at /var/run/secrets/[kubernetes.io/serviceaccount/token](http://kubernetes.io/serviceaccount/token).



#!/usr/bin/env python3

import os
import sys

import yaml
from kubernetes import client, config
from openshift.dynamic import DynamicClient

# Check if code is running in OpenShift
if "OPENSHIFT_BUILD_NAME" in os.environ:
    config.load_incluster_config()
    file_namespace = open(
        "/run/secrets/[kubernetes.io/serviceaccount/namespace](http://kubernetes.io/serviceaccount/namespace)", "r"
    )
    if file_namespace.mode == "r":
        namespace = file_namespace.read()
        print("namespace: %s\n" %(namespace))
else:
    config.load_kube_config()

# Create a client config
k8s_config = client.Configuration()

k8s_client = client.api_client.ApiClient(configuration=k8s_config)
dyn_client = DynamicClient(k8s_client)

v1_projects = dyn_client.resources.get(api_version="[project.openshift.io/v1](http://project.openshift.io/v1)", kind="Project")

project_list = v1_projects.get()

for project in project_list.items:
    print("Project Name: %s" % ([project.metadata.name](http://project.metadata.name/)))

running locally;
oc login -u user https://ocp.lab.example.com/

./cmdlineclient.py
ProjectA
ProjectB
```
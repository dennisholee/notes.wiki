
# ECS

## SSH to ECS

```
export PEM_KEY_FILE=
export ECS_IP=

eval `ssh-agent`
ssh-add ${PEM_KEY_FILE}
ssh -A root ${ECS_IP}
```
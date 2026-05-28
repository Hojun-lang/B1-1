# Linux Server Operation Mission

## 1. 실습 환경

* OS: Ubuntu 22.04 LTS
* Environment: Linux Container / VM
* AGENT_HOME: `/home/agent-admin/agent-app`
* APP PORT: `15034`
* SSH PORT: `20022`

---

# 2. 기본 보안 설정

## 2-1. SSH 포트 변경 및 Root 원격 접속 차단

### 설정 파일 백업

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
```

### SSH 설정 변경

```bash
sudo sed -i 's/^#\?Port .*/Port 20022/' /etc/ssh/sshd_config
sudo sed -i 's/^#\?PermitRootLogin .*/PermitRootLogin no/' /etc/ssh/sshd_config
```

### 설정 확인

```bash
grep -E "^(Port|PermitRootLogin)" /etc/ssh/sshd_config
```

### SSH 재시작

```bash
sudo systemctl restart ssh
```

### SSH 포트 리슨 확인

```bash
sudo ss -tulnp | grep sshd
```

---

# 3. 방화벽 설정 (UFW)

## 3-1. UFW 초기화 및 정책 설정

```bash
sudo ufw --force reset

sudo ufw default deny incoming
sudo ufw default allow outgoing
```

## 3-2. 허용 포트 등록

```bash
sudo ufw allow 20022/tcp
sudo ufw allow 15034/tcp
```

## 3-3. UFW 활성화

```bash
sudo ufw --force enable
```

## 3-4. 방화벽 상태 확인

```bash
sudo ufw status verbose
```

### Expected Result

```text
20022/tcp ALLOW IN Anywhere
15034/tcp ALLOW IN Anywhere
```

---

# 4. 계정 및 그룹 구성

## 4-1. 그룹 생성

```bash
sudo groupadd agent-common
sudo groupadd agent-core
```

## 4-2. 사용자 생성

```bash
sudo useradd -m -s /bin/bash agent-admin
sudo useradd -m -s /bin/bash agent-dev
sudo useradd -m -s /bin/bash agent-test
```

## 4-3. 그룹 할당

```bash
sudo usermod -aG agent-common,agent-core agent-admin
sudo usermod -aG agent-common,agent-core agent-dev
sudo usermod -aG agent-common agent-test
```

## 4-4. 사용자 확인

```bash
id agent-admin
id agent-dev
id agent-test
```

---

# 5. 디렉토리 구조 및 권한 설정

## 5-1. 디렉토리 생성

```bash
sudo mkdir -p /home/agent-admin/agent-app/upload_files
sudo mkdir -p /home/agent-admin/agent-app/api_keys
sudo mkdir -p /home/agent-admin/agent-app/bin
sudo mkdir -p /var/log/agent-app
```

## 5-2. 소유자 및 그룹 설정

```bash
sudo chown -R agent-admin:agent-core /home/agent-admin/agent-app
sudo chown -R agent-admin:agent-core /var/log/agent-app
```

## 5-3. upload_files 권한 설정

```bash
sudo chgrp agent-common /home/agent-admin/agent-app/upload_files
sudo chmod 770 /home/agent-admin/agent-app/upload_files
```

## 5-4. api_keys 권한 설정

```bash
sudo chgrp agent-core /home/agent-admin/agent-app/api_keys
sudo chmod 770 /home/agent-admin/agent-app/api_keys
```

## 5-5. 로그 디렉토리 권한 설정

```bash
sudo chgrp agent-core /var/log/agent-app
sudo chmod 770 /var/log/agent-app
```

## 5-6. 기본 디렉토리 권한 설정

```bash
sudo chmod 750 /home/agent-admin/agent-app
sudo chmod 750 /home/agent-admin/agent-app/bin
```

---

# 6. 환경 변수 설정

## 6-1. .bashrc 등록

```bash
sudo -u agent-admin bash -c 'cat >> ~/.bashrc <<EOF

export AGENT_HOME=/home/agent-admin/agent-app
export AGENT_PORT=15034
export AGENT_UPLOAD_DIR=\$AGENT_HOME/upload_files
export AGENT_KEY_PATH=\$AGENT_HOME/api_keys/t_secret.key
export AGENT_LOG_DIR=/var/log/agent-app

EOF'
```

## 6-2. 환경 변수 확인

```bash
sudo -iu agent-admin

echo $AGENT_HOME
echo $AGENT_PORT
echo $AGENT_UPLOAD_DIR
echo $AGENT_KEY_PATH
echo $AGENT_LOG_DIR
```

---

# 7. API Key 파일 생성

## 7-1. Key 파일 생성

```bash
echo "agent_api_key_test" | sudo tee /home/agent-admin/agent-app/api_keys/t_secret.key
```

## 7-2. 권한 설정

```bash
sudo chown agent-admin:agent-core /home/agent-admin/agent-app/api_keys/t_secret.key
sudo chmod 660 /home/agent-admin/agent-app/api_keys/t_secret.key
```

## 7-3. 파일 확인

```bash
ls -l /home/agent-admin/agent-app/api_keys
```

---

# 8. 애플리케이션 실행

## 8-1. 앱 실행

```bash
sudo -iu agent-admin

cd $AGENT_HOME

python3 agent_app.py
```

## 8-2. 성공 기준

```text
Boot Sequence 1 [OK]
Boot Sequence 2 [OK]
Boot Sequence 3 [OK]
Boot Sequence 4 [OK]
Boot Sequence 5 [OK]

Agent READY
```

## 8-3. LISTEN 포트 확인

```bash
sudo ss -tulnp | grep 15034
```

---

# 9. monitor.sh 구현

## 9-1. monitor.sh 생성

```bash
sudo nano /home/agent-admin/agent-app/bin/monitor.sh
```

## 9-2. monitor.sh 코드

```bash
#!/usr/bin/env bash

set -u

APP_NAME="agent_app.py"
APP_PORT="15034"
LOG_FILE="/var/log/agent-app/monitor.log"

MAX_SIZE=$((10 * 1024 * 1024))
MAX_FILES=10

timestamp() {
  date "+%Y-%m-%d %H:%M:%S"
}

warn() {
  echo "[$(timestamp)] [WARNING] $1"
}

fail() {
  echo "[$(timestamp)] [ERROR] $1"
  exit 1
}

rotate_log() {
  if [ -f "$LOG_FILE" ]; then
    size=$(stat -c%s "$LOG_FILE" 2>/dev/null || echo 0)

    if [ "$size" -ge "$MAX_SIZE" ]; then
      i=$((MAX_FILES - 1))

      while [ "$i" -ge 1 ]; do
        if [ -f "${LOG_FILE}.${i}" ]; then
          mv "${LOG_FILE}.${i}" "${LOG_FILE}.$((i + 1))"
        fi
        i=$((i - 1))
      done

      mv "$LOG_FILE" "${LOG_FILE}.1"
      touch "$LOG_FILE"
      chmod 660 "$LOG_FILE"
    fi
  else
    touch "$LOG_FILE"
    chmod 660 "$LOG_FILE"
  fi

  if [ -f "${LOG_FILE}.$((MAX_FILES + 1))" ]; then
    rm -f "${LOG_FILE}.$((MAX_FILES + 1))"
  fi
}

check_process() {
  PID=$(pgrep -f "$APP_NAME" | head -n 1 || true)

  if [ -z "$PID" ]; then
    fail "Process not running: $APP_NAME"
  fi
}

check_port() {
  if ! ss -tuln | grep -q ":${APP_PORT} "; then
    fail "Port not listening: ${APP_PORT}"
  fi
}

check_firewall() {
  if command -v ufw >/dev/null 2>&1; then
    status=$(ufw status 2>/dev/null | head -n 1 || true)

    if ! echo "$status" | grep -qi "active"; then
      warn "UFW is not active"
    fi
  fi
}

collect_cpu() {
  top -bn1 | awk -F',' '/Cpu\(s\)/ {
    for (i=1; i<=NF; i++) {
      if ($i ~ /id/) {
        gsub(/[^0-9.]/, "", $i)
        printf "%.1f", 100 - $i
      }
    }
  }'
}

collect_mem() {
  free | awk '/Mem:/ { printf "%.1f", ($3 / $2) * 100 }'
}

collect_disk() {
  df / | awk 'NR==2 { gsub("%", "", $5); print $5 }'
}

check_thresholds() {
  cpu_int=${CPU%.*}
  mem_int=${MEM%.*}

  if [ "$cpu_int" -gt 20 ]; then
    warn "CPU usage is high: ${CPU}%"
  fi

  if [ "$mem_int" -gt 10 ]; then
    warn "Memory usage is high: ${MEM}%"
  fi

  if [ "$DISK_USED" -gt 80 ]; then
    warn "Disk usage is high: ${DISK_USED}%"
  fi
}

main() {
  check_process
  check_port
  check_firewall

  CPU=$(collect_cpu)
  MEM=$(collect_mem)
  DISK_USED=$(collect_disk)

  check_thresholds
  rotate_log

  echo "[$(timestamp)] PID:${PID} CPU:${CPU}% MEM:${MEM}% DISK_USED:${DISK_USED}%" >> "$LOG_FILE"
}

main
```

---

# 10. monitor.sh 권한 설정

## 10-1. 소유자 및 그룹 설정

```bash
sudo chown agent-dev:agent-core /home/agent-admin/agent-app/bin/monitor.sh
```

## 10-2. 실행 권한 부여

```bash
sudo chmod 750 /home/agent-admin/agent-app/bin/monitor.sh
```

## 10-3. 권한 확인

```bash
ls -l /home/agent-admin/agent-app/bin/monitor.sh
```

Expected:

```text
-rwxr-x--- 1 agent-dev agent-core ...
```

---

# 11. monitor.sh 실행 테스트

## 11-1. 수동 실행

```bash
sudo -u agent-admin /home/agent-admin/agent-app/bin/monitor.sh
```

## 11-2. 로그 확인

```bash
tail -n 5 /var/log/agent-app/monitor.log
```

Expected:

```text
[2026-05-29 12:00:00] PID:1234 CPU:3.1% MEM:8.5% DISK_USED:42%
```

---

# 12. cron 자동 실행 설정

## 12-1. crontab 수정

```bash
sudo -u agent-admin crontab -e
```

## 12-2. 매분 실행 등록

```cron
* * * * * /home/agent-admin/agent-app/bin/monitor.sh >> /var/log/agent-app/monitor-cron.out 2>&1
```

## 12-3. 등록 확인

```bash
sudo -u agent-admin crontab -l
```

## 12-4. 자동 실행 확인

1~2분 대기 후:

```bash
tail -n 10 /var/log/agent-app/monitor.log
```

---

# 13. 제출용 검증 명령어

## SSH 설정 확인

```bash
grep -E "^(Port|PermitRootLogin)" /etc/ssh/sshd_config
```

```bash
sudo ss -tulnp | grep sshd
```

---

## 방화벽 확인

```bash
sudo ufw status verbose
```

---

## 계정 / 그룹 확인

```bash
id agent-admin
id agent-dev
id agent-test
```

---

## 디렉토리 권한 확인

```bash
ls -ld /home/agent-admin/agent-app
ls -ld /home/agent-admin/agent-app/upload_files
ls -ld /home/agent-admin/agent-app/api_keys
ls -ld /var/log/agent-app
```

---

## monitor.sh 권한 확인

```bash
ls -l /home/agent-admin/agent-app/bin/monitor.sh
```

---

## 환경 변수 확인

```bash
echo $AGENT_HOME
echo $AGENT_PORT
echo $AGENT_UPLOAD_DIR
echo $AGENT_KEY_PATH
echo $AGENT_LOG_DIR
```

---

## 앱 포트 확인

```bash
sudo ss -tulnp | grep 15034
```

---

## monitor.log 확인

```bash
tail -n 10 /var/log/agent-app/monitor.log
```

---

## cron 등록 확인

```bash
sudo -u agent-admin crontab -l
```

---

# 14. 트러블슈팅

## systemctl 사용 불가

Container 환경에서는 systemctl이 동작하지 않을 수 있다.

이 경우:

* sshd_config 수정 여부 확인
* ss 명령어 기반 리슨 포트 확인
* 설정 파일 검증 결과 제출

방식으로 대체하였다.

---

# 15. 학습 내용 정리

* SSH 포트 변경 및 Root 원격 접속 차단을 통해 기본 서버 보안을 강화할 수 있었다.
* 최소 권한 원칙 기반으로 계정과 그룹을 분리하였다.
* 공용 디렉토리(upload_files)와 민감 디렉토리(api_keys, logs)를 ACL/권한 기반으로 분리하였다.
* Bash 기반 모니터링 자동화 스크립트를 구현하였다.
* cron 기반 주기 실행으로 서버 상태를 지속적으로 기록하였다.
* 로그 로테이션 정책을 적용하여 운영 환경에서 로그 파일 폭증을 방지하였다.

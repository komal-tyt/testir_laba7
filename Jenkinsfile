pipeline {
    agent any

    stages {
        stage('Установка QEMU') {
            steps {
                sh '''
                    echo "Обновляем пакеты и устанавливаем QEMU..." > qemu_install_report.txt
                    apt-get update >> qemu_install_report.txt 2>&1
                    apt-get install -y qemu-system-arm coreutils >> qemu_install_report.txt 2>&1
                    echo "Проверяем установку:" >> qemu_install_report.txt
                    which qemu-system-arm >> qemu_install_report.txt
                    which timeout >> qemu_install_report.txt
                    qemu-system-arm --version >> qemu_install_report.txt
                    echo "Установка QEMU завершена" >> qemu_install_report.txt
                '''
            }
            post {
                always {
                    archiveArtifacts artifacts: 'qemu_install_report.txt', allowEmptyArchive: true
                }
            }
        }

        stage('Проверка файлов') {
            steps {
                sh '''
                    echo "=== ОТЧЕТ ПРОВЕРКИ ФАЙЛОВ ===" > file_check_report.txt
                    echo "Текущая директория:" >> file_check_report.txt
                    pwd >> file_check_report.txt
                    ls -la >> file_check_report.txt
                    echo "Проверяем наличие образа OpenBMC:" >> file_check_report.txt
                    if [ -f "/var/jenkins_home/romulus/obmc-phosphor-image-romulus-20251013060205.static.mtd" ]; then
                        echo "Образ найден!" >> file_check_report.txt
                    else
                        echo "ОБРАЗ НЕ НАЙДЕН!" >> file_check_report.txt
                    fi
                '''
            }
            post {
                always {
                    archiveArtifacts artifacts: 'file_check_report.txt', allowEmptyArchive: true
                }
            }
        }

        stage('Запуск QEMU') {
            steps {
                sh '''
                    echo "=== ОТЧЕТ ЗАПУСКА QEMU ===" > qemu_start_report.txt
                    echo "Запускаем QEMU с OpenBMC..." >> qemu_start_report.txt
                    qemu-system-arm -m 256 -M romulus-bmc -nographic \
                      -drive file="/var/jenkins_home/romulus/obmc-phosphor-image-romulus-20251013060205.static.mtd",format=raw,if=mtd \
                      -net nic \
                      -net user,hostfwd=:0.0.0.0:2222-:22,hostfwd=:0.0.0.0:2443-:443,hostfwd=udp:0.0.0.0:2623-:623,hostname=qemu &

                    echo "QEMU запущен в фоне" >> qemu_start_report.txt
                    echo "Ждем 40 секунд для загрузки системы..." >> qemu_start_report.txt
                    sleep 40
                    echo "QEMU запущен и работает" >> qemu_start_report.txt
                '''
            }
            post {
                always {
                    archiveArtifacts artifacts: 'qemu_start_report.txt', allowEmptyArchive: true
                }
            }
        }

        stage('Базовые тесты доступности') {
            steps {
                sh '''
                    echo "=== ОТЧЕТ БАЗОВЫХ ТЕСТОВ ===" > basic_tests_report.txt
                    echo "--- ЗАПУСК АВТОТЕСТОВ ---" >> basic_tests_report.txt

                    echo "1. Тестируем веб-интерфейс..." >> basic_tests_report.txt
                    if curl -k https://127.0.0.1:2443 >> basic_tests_report.txt 2>&1; then
                        echo "Веб-интерфейс работает" >> basic_tests_report.txt
                    else
                        echo "Веб-интерфейс не работает" >> basic_tests_report.txt
                    fi

                    echo "2. Тестируем Redfish API..." >> basic_tests_report.txt
                    if curl -k https://127.0.0.1:2443/redfish/v1 >> basic_tests_report.txt 2>&1; then
                        echo "Redfish API работает" >> basic_tests_report.txt
                    else
                        echo "Redfish API не работает" >> basic_tests_report.txt
                    fi
                '''
            }
            post {
                always {
                    archiveArtifacts artifacts: 'basic_tests_report.txt', allowEmptyArchive: true
                }
            }
        }

        stage('WebUI Тест страниц') {
            steps {
                sh '''
                    echo "=== ОТЧЕТ WEBUI ТЕСТИРОВАНИЯ ===" > webui_tests_report.txt
                    echo "ТЕСТ СТРАНИЦ WEBUI" >> webui_tests_report.txt

                    echo "1. Главная страница..." >> webui_tests_report.txt
                    if curl -k -s -f "https://127.0.0.1:2443/?next=/redfish/v1/Systems/system/#/" >> webui_tests_report.txt 2>&1; then
                        echo "главная страница доступна" >> webui_tests_report.txt
                    else
                        echo "главная страница недоступна" >> webui_tests_report.txt
                    fi

                    echo "2. Проверяем основные страницы..." >> webui_tests_report.txt
                    for page in "/?next=/redfish/v1/Systems/system/#/" "/?next=/redfish/v1/Systems/system/#/login"; do
                        STATUS=$(curl -s -k -o /dev/null -w "%{http_code}" "https://127.0.0.1:2443${page}" 2>/dev/null || echo "FAILED")
                        echo "Страница ${page}: ${STATUS}" >> webui_tests_report.txt
                    done
                '''
            }
            post {
                always {
                    archiveArtifacts artifacts: 'webui_tests_report.txt', allowEmptyArchive: true
                }
            }
        }

        stage('Нагрузочное тестирование') {
            steps {
                sh '''
                    echo "=== ОТЧЕТ НАГРУЗОЧНОГО ТЕСТИРОВАНИЯ ===" > load_test_report.txt
                    echo "ПРОСТОЕ НАГРУЗОЧНОЕ ТЕСТИРОВАНИЕ" >> load_test_report.txt

                    echo "1. Делаем 20 быстрых запросов к API..." >> load_test_report.txt
                    for i in {1..20}; do
                        curl -s -k "https://127.0.0.1:2443/redfish/v1" > /dev/null
                        echo -n "." >> load_test_report.txt
                    done
                    echo "" >> load_test_report.txt
                    echo "20 запросов выполнено" >> load_test_report.txt

                    echo "2. Проверяем что система жива после нагрузки..." >> load_test_report.txt
                    if curl -k -s "https://127.0.0.1:2443/redfish/v1" >> load_test_report.txt 2>&1; then
                        echo "Система работает после нагрузки" >> load_test_report.txt
                    else
                        echo "Система не работает после нагрузки" >> load_test_report.txt
                    fi
                '''
            }
            post {
                always {
                    archiveArtifacts artifacts: 'load_test_report.txt', allowEmptyArchive: true
                }
            }
        }
    }

    post {
        always {
            echo "ВСЕ ОТЧЕТЫ СОХРАНЕНЫ В АРТЕФАКТАХ JENKINS"
            sh '''
                echo "=== ФИНАЛЬНЫЙ ОТЧЕТ ===" > final_report.txt
                echo "Все этапы выполнения завершены" >> final_report.txt
                echo "Отчеты по каждому этапу:" >> final_report.txt
                echo "- qemu_install_report.txt - установка QEMU" >> final_report.txt
                echo "- file_check_report.txt - проверка файлов" >> final_report.txt
                echo "- qemu_start_report.txt - запуск QEMU" >> final_report.txt
                echo "- basic_tests_report.txt - базовые тесты" >> final_report.txt
                echo "- webui_tests_report.txt - WebUI тесты" >> final_report.txt
                echo "- load_test_report.txt - нагрузочное тестирование" >> final_report.txt
                echo "Все отчеты доступны в разделе Artifacts" >> final_report.txt
            '''
            archiveArtifacts artifacts: 'final_report.txt', allowEmptyArchive: true
        }
    }
}

pipeline {
    agent any

    stages {
        stage('Запуск QEMU') {
            steps {
                echo "ЗАПУСК QEMU"

                sh '''
                    echo "Запускаем QEMU на 30 секунд для теста..."
                    timeout 30s qemu-system-arm -m 256 -M romulus-bmc -nographic \
                      -drive file="./obmc-phosphor-image-romulus-20251013060205.static.mtd",format=raw,if=mtd \
                      -net nic \
                      -net user,hostfwd=:0.0.0.0:2222-:22,hostfwd=:0.0.0.0:2443-:443,hostfwd=udp:0.0.0.0:2623-:623,hostname=qemu

                    echo "ЗАПУСК ВЫПОЛНЕН!"
                '''
            }
        }
    }


}

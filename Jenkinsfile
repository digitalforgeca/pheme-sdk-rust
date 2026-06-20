pipeline {
    agent any

    environment {
        CARGO_HOME = "${WORKSPACE}/.cargo"
        RUSTUP_HOME = "${WORKSPACE}/.rustup"
        PATH = "${WORKSPACE}/.cargo/bin:${env.PATH}"
    }

    stages {
        stage('Toolchain') {
            steps {
                sh 'rustup update stable'
                sh 'rustup component add clippy rustfmt'
                sh 'cargo --version'
            }
        }

        stage('Check') {
            steps {
                sh 'cargo check --all-targets'
            }
        }

        stage('Format') {
            steps {
                sh 'cargo fmt --check'
            }
        }

        stage('Clippy') {
            steps {
                sh 'cargo clippy --all-targets -- -D warnings'
            }
        }

        stage('Test') {
            steps {
                sh 'cargo test --all-features'
            }
        }

        stage('Build (release)') {
            steps {
                sh 'cargo build --release'
            }
        }
    }

    post {
        always {
            cleanWs()
        }
    }
}

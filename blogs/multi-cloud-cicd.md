---
layout: default
title: Multi-Cloud CI/CD Implementation
---

# Multi-Cloud CI/CD Implementation Guide

Delivering software reliably across AWS, Azure, DigitalOcean, and Huawei Cloud requires a portable pipeline, consistent environments, and clear separation of concerns. This guide shows a practical reference approach and working pipeline examples for GitHub Actions, GitLab CI, Azure DevOps, Jenkins, and Bitbucket Pipelines.

## Goals
- Consistent build, test, security scan, and deploy steps across providers
- Reusable artifacts and infrastructure definitions
- Strict secrets management and least-privilege credentials
- Fast feedback with parallelism and caching

## Reference Architecture
- Source control: GitHub, GitLab, Bitbucket, or Azure Repos
- CI runner: native runners or self-hosted
- Container registry: a neutral registry (e.g., Docker Hub, GHCR) or per-cloud
- IaC: Terraform for multi-cloud infra; separate state per environment
- Deployments: cloud-native (ECS/EKS, AKS, Droplets/K8s on DigitalOcean, Huawei CCE)
- Observability: OpenTelemetry, Prometheus/Grafana; logs in provider-native stores

## Prerequisites
- Dockerfile for the app
- Tests runnable via a single command (e.g., `pytest`, `npm test`)
- Terraform modules for each target cloud
- Cloud credentials provided via CI secrets

## Common Steps (portable across CI systems)
1. Check out code
2. Set up language toolchain and dependency caching
3. Build image with a unique tag (commit SHA)
4. Run unit/integration tests
5. Scan image (optional but recommended)
6. Push image to registry
7. Deploy with IaC or cloud-specific CLIs

Use an image tag strategy like `app:sha-<shortsha>` plus a `latest`/environment tag.

---

## Example: GitHub Actions
```yaml
name: ci
on: [push]
jobs:
  build-test-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - name: Cache npm
        uses: actions/cache@v4
        with:
          path: ~/.npm
          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
      - run: npm ci
      - run: npm test --if-present
      - name: Build image
        run: docker build -t ${{ github.repository }}:sha-${{ github.sha }} .
      - name: Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Push image
        run: |
          docker tag ${{ github.repository }}:sha-${{ github.sha }} ghcr.io/${{ github.repository }}:sha-${{ github.sha }}
          docker push ghcr.io/${{ github.repository }}:sha-${{ github.sha }}
  deploy-aws:
    needs: build-test-push
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - name: Configure AWS
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      - name: Terraform apply (AWS)
        working-directory: infra/aws
        run: |
          terraform init -backend-config=backend.hcl
          terraform apply -auto-approve -var image_tag=sha-${{ github.sha }}
```

## Example: GitLab CI
```yaml
stages: [build, test, push, deploy]
variables:
  IMAGE_TAG: sha-$CI_COMMIT_SHORT_SHA
build:
  stage: build
  image: docker:24
  services: [docker:24-dind]
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$IMAGE_TAG .

test:
  stage: test
  image: node:20
  script:
    - npm ci
    - npm test --if-present

push:
  stage: push
  image: docker:24
  services: [docker:24-dind]
  script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin $CI_REGISTRY
    - docker push $CI_REGISTRY_IMAGE:$IMAGE_TAG

deploy_azure:
  stage: deploy
  image: hashicorp/terraform:1.7
  script:
    - cd infra/azure
    - terraform init -backend-config=backend.hcl
    - terraform apply -auto-approve -var image_tag=$IMAGE_TAG
```

## Example: Azure DevOps (azure-pipelines.yml)
```yaml
trigger:
- main
pool:
  vmImage: ubuntu-latest
steps:
- checkout: self
- task: NodeTool@0
  inputs:
    versionSpec: '20.x'
- script: |
    npm ci
    npm test --if-present
  displayName: Install & Test
- task: Docker@2
  inputs:
    command: buildAndPush
    repository: $(Build.Repository.Name)
    containerRegistry: '$(dockerRegistryServiceConnection)'
    tags: |
      sha-$(Build.SourceVersion)
- task: TerraformTaskV4@4
  inputs:
    provider: 'azurerm'
    command: 'apply'
    workingDirectory: 'infra/azure'
    environmentServiceNameAzureRM: '$(azureServiceConnection)'
    backendServiceArm: '$(azureServiceConnection)'
    ensureBackend: true
    commandOptions: '-auto-approve -var image_tag=sha-$(Build.SourceVersion)'
```

## Example: Jenkins (Jenkinsfile)
```groovy
pipeline {
  agent any
  environment {
    IMAGE_TAG = "sha-${env.GIT_COMMIT.take(7)}"
  }
  stages {
    stage('Checkout') { steps { checkout scm } }
    stage('Install & Test') {
      tools { nodejs 'node20' }
      steps { sh 'npm ci && npm test --if-present' }
    }
    stage('Build') {
      steps { sh 'docker build -t myapp:${IMAGE_TAG} .' }
    }
    stage('Push') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'registry-creds', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
          sh 'echo $PASS | docker login -u $USER --password-stdin registry.example.com'
        }
        sh 'docker tag myapp:${IMAGE_TAG} registry.example.com/myapp:${IMAGE_TAG}'
        sh 'docker push registry.example.com/myapp:${IMAGE_TAG}'
      }
    }
    stage('Deploy DO') {
      steps {
        dir('infra/digitalocean') {
          sh 'terraform init -input=false'
          sh "terraform apply -auto-approve -var image_tag=${IMAGE_TAG}"
        }
      }
    }
  }
}
```

## Example: Bitbucket Pipelines
```yaml
image: node:20
pipelines:
  default:
    - step:
        name: Install & Test
        caches: [node]
        script:
          - npm ci
          - npm test --if-present
    - step:
        name: Build & Push
        services: [docker]
        script:
          - docker build -t $BITBUCKET_REPO_SLUG:sha-$BITBUCKET_COMMIT .
          - echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin
          - docker tag $BITBUCKET_REPO_SLUG:sha-$BITBUCKET_COMMIT registry.example.com/app:sha-$BITBUCKET_COMMIT
          - docker push registry.example.com/app:sha-$BITBUCKET_COMMIT
    - step:
        name: Deploy Huawei Cloud
        script:
          - cd infra/huawei
          - terraform init -input=false
          - terraform apply -auto-approve -var image_tag=sha-$BITBUCKET_COMMIT
```

---

## Secrets Management
- Store all credentials in the CI system’s secret store
- Use short-lived federated credentials where available (OIDC to AWS/Azure)
- Never bake secrets into images or repos

## Caching & Speed
- Cache package managers and Docker layers
- Parallelize test matrices (language versions, OSes)
- Skip deploy on non-main branches

## Artifacts & Promotion
- Produce immutable images per commit
- Promote the same artifact from dev → staging → prod (no rebuilds)

## Infrastructure as Code
- Use Terraform workspaces or separate state per environment
- Validate with `terraform fmt` and `terraform validate` in CI
- Policy-as-code with Sentinel/Open Policy Agent if required

## Deployment Strategies
- Rolling updates for K8s
- Blue/Green or Canary for high-risk releases
- Health checks and automatic rollbacks

## Observability & Ops
- Emit structured logs and traces; centralize in cloud-native tools
- SLOs and alerts per environment

## Security & Compliance
- SAST/Dependency scans in CI
- Container image scanning before push
- Sign images (cosign) and verify in admission controllers

## Checklist
- CI templates stored in `.ci/` and reused across repos
- One-click environment creation via Terraform
- Document runbooks and rollback procedures

## Conclusion
With portable pipelines, Terraform-based infrastructure, and strict governance, you can deliver reliably across AWS, Azure, DigitalOcean, and Huawei Cloud while keeping developer workflows simple and fast.


# Yarrow-Mullein Bank Application

COMP-4001 - Developing in a DevOps Environment

Assignment 6 Part 3

Student: Sumanpreet Singh
Student ID: 0418819

This project uses Docker, Kubernetes, GitHub Actions and
Argo CD to automate the deployment of the banking application.

GitHub Actions builds the application images and updates
the Kubernetes manifests in the GitOps repository.

Argo CD monitors the GitOps repository and synchronizes
the application with the Kubernetes cluster.

# Apache Performance Tuning Project

## Objective
To implement and verify web server performance tuning techniques using:
- Browser caching
- Gzip compression
- OS-level tuning with tuned

## Environment
- OS: RHEL-based Linux
- Web Server: Apache HTTPD
- Website Type: Custom Static Website

## Implemented Optimizations
### 1. Browser Caching (mod_expires)
- Enabled Cache-Control and Expires headers
- Verified using curl and browser DevTools

### 2. Gzip Compression (mod_deflate)
- Enabled gzip for HTML, CSS, JS
- Verified on default and custom website

### 3. OS-Level Tuning
- Used tuned daemon
- Applied throughput-performance profile

## Project Structure

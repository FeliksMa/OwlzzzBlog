---
title: {{ printf "%q" (replace .File.ContentBaseName "-" " " | title) }}
date: {{ .Date }}
slug: {{ printf "%q" .File.ContentBaseName }}
draft: true
description: ""
categories: []
tags: []
# image: "cover.jpg"
---


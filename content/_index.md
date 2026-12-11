---
# Leave the homepage title empty to use the site title
title: ''
date: 2022-10-24
type: landing

design:
  # Default section spacing
  spacing: '6rem'

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
      text: ''
      # Show a call-to-action button under your biography? (optional)
      button:
        text: Resume
        url: uploads/GaoxiangZhao-resume.pdf
      headings:
        about: ''
        education: ''
        interests: ''
    design:
      css_class: hbx-bg-gradient
      avatar:
        size: medium
        shape: circle

  - block: markdown
    content:
      title: '🔬 My Research'
      subtitle: ''
      text: |-
        I’m broadly interested in **Robot Learning**, **Graphics** and **3D Vision**.

        Currently I'm working on **humanoid robot learning**.

        During my undergrad, I worked on computer graphics, especially light transport simulation. At that time, my dream was to create a virtual world with accurate physics and geometry.

        Now, I want to help robots better understand the **physics and geometry** of the world, whether through simulation or beyond it.
    design:
      columns: '1'

  - block: collection
    id: publications
    content:
      title: 'Publications'
      filters:
        folders:
          - publications
      # 0 = show all publications (the block defaults to 5)
      count: 0
    design:
      view: citation

  - block: markdown
    id: experience
    content:
      title: '💼 Experience'
      subtitle: ''
      text: |-
        **Research Assistant | GRASP Lab, University of Pennsylvania**  
        *December 2025 – Present | Philadelphia, USA*  
        Current research on humanoid robot learning: whole-body control policies learned from human demonstration data, with imitation learning, reinforcement learning and world models.

        **Research Intern | Tencent LightSpeed Studios**  
        *June 2026 – August 2026 | Shenzhen, China*  
        Worked on agentic 3D scene generation and 3D asset generation.

        **Research Intern | Manycore Tech**    
        *August 2024 – November 2024 | Hangzhou, China*  
        Developed Monte-Carlo physically-based rendering algorithms for a production-scale rendering pipeline supporting photorealistic synthetic data generation.
    design:
      columns: '1'

  - block: collection
    id: projects
    content:
      title: 'Selected Projects'
      filters:
        folders:
          - projects
      sort_by: Weight
      sort_ascending: true
      # 0 = show all projects (the block defaults to 5)
      count: 0
    design:
      view: card
      fill_image: false

---

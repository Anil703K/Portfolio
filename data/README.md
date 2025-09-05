# Data Directory

This directory contains JSON data files for the portfolio website.

## projects.json

Contains project information that gets dynamically loaded into the projects section.

### Structure

```json
{
  "projects": [
    {
      "id": 1,
      "title": "Project Title",
      "description": "Project description",
      "category": "Web|ML|Mobile|Desktop",
      "image": "path/to/image.jpg",
      "tech": ["Tech1", "Tech2", "Tech3"],
      "liveDemo": "https://demo-url.com",
      "code": "https://github.com/username/repo",
      "featured": true|false
    }
  ],
  "categories": [
    {
      "id": "web",
      "name": "Web",
      "count": 5
    }
  ]
}
```

### Fields

- **id**: Unique identifier for the project
- **title**: Project name
- **description**: Brief project description
- **category**: Project category (used for filtering)
- **image**: Path to project image (currently using placeholder icons)
- **tech**: Array of technologies used
- **liveDemo**: URL to live demo
- **code**: URL to source code (GitHub, etc.)
- **featured**: Whether project should be highlighted

### Categories

- **Web**: Web applications and websites
- **ML**: Machine learning and AI projects
- **Mobile**: Mobile applications
- **Desktop**: Desktop applications

### Customization

1. **Add New Projects**: Add new project objects to the `projects` array
2. **Update Links**: Replace placeholder URLs with actual project links
3. **Add Images**: Place project images in `/assets/img/` and update image paths
4. **Modify Categories**: Add or remove categories as needed
5. **Update Counts**: Ensure category counts match the actual number of projects

### Image Requirements

- Recommended size: 400x300px
- Format: JPG, PNG, or WebP
- Place in `/assets/img/` directory
- Update image paths in projects.json

### Notes

- The system automatically generates appropriate icons for each category
- Projects are filtered by category using JavaScript
- All projects are displayed by default
- Featured projects can be highlighted with special styling
- Tech tags are automatically rendered as badges 
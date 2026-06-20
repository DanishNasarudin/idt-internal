# Public Navbar API Contract

External subdomains/repos can read the public navbar from:

```txt
GET /api/public-navbar
```

Authentication is server-to-server:

```txt
Authorization: Bearer <CLERK_SECRET_KEY>
```

Do not call this endpoint directly from browser code because the bearer token must stay secret.

## Success Response

Status: `200`

```ts
type PublicNavbarResponse = {
  items: PublicNavbarItem[];
  tree: PublicNavbarTreeItem[];
};

type PublicNavbarItem = {
  id: string;
  label: string;
  href: string;
  order: number;
  visible: boolean;
  parentId: string | null;
};

type PublicNavbarTreeItem = PublicNavbarItem & {
  children: PublicNavbarTreeItem[];
};
```

`items` is the flat database list ordered by `order` ascending. `tree` is the same data nested by `parentId`; each item in `tree` has a `children` array sorted by `order`.

The response currently includes both visible and hidden items. Consumers should only render items where `visible === true`.

Example:

```json
{
  "items": [
    {
      "id": "home",
      "label": "Home",
      "href": "/",
      "order": 1,
      "visible": true,
      "parentId": null
    },
    {
      "id": "about",
      "label": "About",
      "href": "/about",
      "order": 2,
      "visible": true,
      "parentId": null
    },
    {
      "id": "team",
      "label": "Team",
      "href": "/about/team",
      "order": 1,
      "visible": true,
      "parentId": "about"
    }
  ],
  "tree": [
    {
      "id": "home",
      "label": "Home",
      "href": "/",
      "order": 1,
      "visible": true,
      "parentId": null,
      "children": []
    },
    {
      "id": "about",
      "label": "About",
      "href": "/about",
      "order": 2,
      "visible": true,
      "parentId": null,
      "children": [
        {
          "id": "team",
          "label": "Team",
          "href": "/about/team",
          "order": 1,
          "visible": true,
          "parentId": "about",
          "children": []
        }
      ]
    }
  ]
}
```

## Error Responses

Unauthorized requests return:

```json
{
  "error": "Unauthorized"
}
```

Status: `401`

Unexpected server/database errors return:

```json
{
  "error": "<error message>"
}
```

Status: `500`

## Usage

```ts
const response = await fetch("https://your-domain.com/api/public-navbar", {
  headers: {
    Authorization: `Bearer ${process.env.CLERK_SECRET_KEY}`,
  },
  cache: "no-store",
});

if (!response.ok) {
  throw new Error(`Failed to fetch navbar: ${response.status}`);
}

const navbar = (await response.json()) as PublicNavbarResponse;
```

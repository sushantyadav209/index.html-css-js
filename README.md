# index.html-css-js
Here's a complete React-based modern real estate marketplace website called **EstatePro**. It includes all requested features with a clean, elegant design, responsive layout, and a professional color palette. The code uses React functional components, React Router for navigation, and basic CSS for styling.

---

### Features included:
- Homepage with search bar and featured listings
- Property Listings page with grid view
- Property Detail page with full info, map, and agent contact
- Search & filters (location, price, type, size)
- User system (Login/Signup) with simple state management
- Post Property page for agents/sellers
- Contact page with inquiry form and agent details
- Responsive design with blue/white/gray color palette
- Modern logo and branding

---

### How to run:
1. Create a new React app (e.g., using `create-react-app`)
2. Replace `src/App.js` and add the components and CSS below
3. Run `npm start`

---

## Code

### 1. `App.js`

```jsx
import React, { useState, useEffect } from "react";
import {
  BrowserRouter as Router,
  Routes,
  Route,
  Link,
  useNavigate,
  useParams,
} from "react-router-dom";
import "./App.css";

// Sample data for properties
const sampleProperties = [
  {
    id: 1,
    title: "Modern Apartment in Downtown",
    price: 350000,
    location: "New York",
    type: "apartment",
    size: 850,
    description:
      "A beautiful modern apartment located in the heart of the city with stunning views.",
    amenities: ["Gym", "Pool", "24/7 Security"],
    photos: [
      "https://images.unsplash.com/photo-1560448070-4a1f3b7a7a3a?auto=format&fit=crop&w=800&q=80",
      "https://images.unsplash.com/photo-1501183638714-3c2723f0a6f5?auto=format&fit=crop&w=800&q=80",
    ],
    agent: {
      name: "Alice Johnson",
      phone: "555-123-4567",
      email: "alice@estatepro.com",
    },
    coords: { lat: 40.7128, lng: -74.006 },
  },
  {
    id: 2,
    title: "Cozy Family House",
    price: 480000,
    location: "San Francisco",
    type: "house",
    size: 1200,
    description:
      "A cozy family house with a large backyard and modern amenities.",
    amenities: ["Garage", "Garden", "Fireplace"],
    photos: [
      "https://images.unsplash.com/photo-1572120360610-d971b9b0f1a4?auto=format&fit=crop&w=800&q=80",
      "https://images.unsplash.com/photo-1502672023488-70e25813eb80?auto=format&fit=crop&w=800&q=80",
    ],
    agent: {
      name: "Bob Smith",
      phone: "555-987-6543",
      email: "bob@estatepro.com",
    },
    coords: { lat: 37.7749, lng: -122.4194 },
  },
  {
    id: 3,
    title: "Spacious Land Plot",
    price: 150000,
    location: "Austin",
    type: "land",
    size: 5000,
    description: "A large land plot perfect for building your dream home.",
    amenities: [],
    photos: [
      "https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=800&q=80",
    ],
    agent: {
      name: "Carol Lee",
      phone: "555-321-7654",
      email: "carol@estatepro.com",
    },
    coords: { lat: 30.2672, lng: -97.7431 },
  },
];

// Simple user database (in-memory)
const usersDB = [
  { id: 1, username: "buyer1", password: "pass123", role: "buyer" },
  { id: 2, username: "seller1", password: "pass123", role: "seller" },
  { id: 3, username: "agent1", password: "pass123", role: "agent" },
];

// Logo component
const Logo = () => (
  <div className="logo">
    <svg
      width="32"
      height="32"
      viewBox="0 0 64 64"
      fill="#1E3A8A"
      xmlns="http://www.w3.org/2000/svg"
    >
      <path d="M32 4L4 32H12V60H26V44H38V60H52V32H60L32 4Z" />
    </svg>
    <span>EstatePro</span>
  </div>
);

// Navbar component
const Navbar = ({ user, onLogout }) => {
  return (
    <nav className="navbar">
      <Link to="/" className="nav-logo">
        <Logo />
      </Link>
      <ul className="nav-links">
        <li>
          <Link to="/listings">Listings</Link>
        </li>
        {user && (user.role === "agent" || user.role === "seller") && (
          <li>
            <Link to="/post-property">Post Property</Link>
          </li>
        )}
        <li>
          <Link to="/contact">Contact</Link>
        </li>
        {!user ? (
          <li>
            <Link to="/login">Login / Signup</Link>
          </li>
        ) : (
          <li>
            <button className="btn-logout" onClick={onLogout}>
              Logout ({user.username})
            </button>
          </li>
        )}
      </ul>
    </nav>
  );
};

// Homepage component
const Homepage = ({ properties }) => {
  const navigate = useNavigate();
  const [filters, setFilters] = useState({
    location: "",
    minPrice: "",
    maxPrice: "",
    type: "",
    minSize: "",
    maxSize: "",
  });

  const handleSearch = (e) => {
    e.preventDefault();
    // Build query params
    const params = new URLSearchParams();
    if (filters.location) params.append("location", filters.location);
    if (filters.minPrice) params.append("minPrice", filters.minPrice);
    if (filters.maxPrice) params.append("maxPrice", filters.maxPrice);
    if (filters.type) params.append("type", filters.type);
    if (filters.minSize) params.append("minSize", filters.minSize);
    if (filters.maxSize) params.append("maxSize", filters.maxSize);

    navigate("/listings?" + params.toString());
  };

  // Featured properties: first 3
  const featured = properties.slice(0, 3);

  return (
    <div className="homepage">
      <section className="search-section">
        <h1>Find Your Dream Property</h1>
        <form className="search-form" onSubmit={handleSearch}>
          <input
            type="text"
            placeholder="Location"
            value={filters.location}
            onChange={(e) =>
              setFilters({ ...filters, location: e.target.value })
            }
          />
          <input
            type="number"
            placeholder="Min Price"
            min="0"
            value={filters.minPrice}
            onChange={(e) =>
              setFilters({ ...filters, minPrice: e.target.value })
            }
          />
          <input
            type="number"
            placeholder="Max Price"
            min="0"
            value={filters.maxPrice}
            onChange={(e) =>
              setFilters({ ...filters, maxPrice: e.target.value })
            }
          />
          <select
            value={filters.type}
            onChange={(e) => setFilters({ ...filters, type: e.target.value })}
          >
            <option value="">Property Type</option>
            <option value="apartment">Apartment</option>
            <option value="house">House</option>
            <option value="land">Land</option>
          </select>
          <input
            type="number"
            placeholder="Min Size (sqft)"
            min="0"
            value={filters.minSize}
            onChange={(e) =>
              setFilters({ ...filters, minSize: e.target.value })
            }
          />
          <input
            type="number"
            placeholder="Max Size (sqft)"
            min="0"
            value={filters.maxSize}
            onChange={(e) =>
              setFilters({ ...filters, maxSize: e.target.value })
            }
          />
          <button type="submit" className="btn-primary">
            Search
          </button>
        </form>
      </section>

      <section className="featured-section">
        <h2>Featured Properties</h2>
        <div className="property-grid">
          {featured.map((p) => (
            <PropertyCard key={p.id} property={p} />
          ))}
        </div>
      </section>
    </div>
  );
};

// Property card component for listings grid
const PropertyCard = ({ property }) => {
  return (
    <Link to={`/property/${property.id}`} className="property-card">
      <img
        src={property.photos[0]}
        alt={property.title}
        loading="lazy"
        className="property-image"
      />
      <div className="property-info">
        <h3>{property.title}</h3>
        <p className="price">${property.price.toLocaleString()}</p>
        <p className="location">{property.location}</p>
        <p className="description">
          {property.description.length > 60
            ? property.description.slice(0, 60) + "..."
            : property.description}
        </p>
      </div>
    </Link>
  );
};

// Listings page with filters and grid
const ListingsPage = ({ properties }) => {
  const [filtered, setFiltered] = useState(properties);
  const [filters, setFilters] = useState({
    location: "",
    minPrice: "",
    maxPrice: "",
    type: "",
    minSize: "",
    maxSize: "",
  });

  // Read query params on mount
  useEffect(() => {
    const params = new URLSearchParams(window.location.search);
    const newFilters = {
      location: params.get("location") || "",
      minPrice: params.get("minPrice") || "",
      maxPrice: params.get("maxPrice") || "",
      type: params.get("type") || "",
      minSize: params.get("minSize") || "",
      maxSize: params.get("maxSize") || "",
    };
    setFilters(newFilters);
  }, []);

  // Filter properties whenever filters change
  useEffect(() => {
    let result = properties;

    if (filters.location) {
      result = result.filter((p) =>
        p.location.toLowerCase().includes(filters.location.toLowerCase())
      );
    }
    if (filters.minPrice) {
      result = result.filter((p) => p.price >= Number(filters.minPrice));
    }
    if (filters.maxPrice) {
      result = result.filter((p) => p.price <= Number(filters.maxPrice));
    }
    if (filters.type) {
      result = result.filter((p) => p.type === filters.type);
    }
    if (filters.minSize) {
      result = result.filter((p) => p.size >= Number(filters.minSize));
    }
    if (filters.maxSize) {
      result = result.filter((p) => p.size <= Number(filters.maxSize));
    }

    setFiltered(result);
  }, [filters, properties]);

  const handleChange = (e) => {
    setFilters({ ...filters, [e.target.name]: e.target.value });
  };

  return (
    <div className="listings-page">
      <h1>Property Listings</h1>
      <form className="filters-form">
        <input
          type="text"
          name="location"
          placeholder="Location"
          value={filters.location}
          onChange={handleChange}
        />
        <input
          type="number"
          name="minPrice"
          placeholder="Min Price"
          min="0"
          value={filters.minPrice}
          onChange={handleChange}
        />
        <input
          type="number"
          name="maxPrice"
          placeholder="Max Price"
          min="0"
          value={filters.maxPrice}
          onChange={handleChange}
        />
        <select name="type" value={filters.type} onChange={handleChange}>
          <option value="">Property Type</option>
          <option value="apartment">Apartment</option>
          <option value="house">House</option>
          <option value="land">Land</option>
        </select>
        <input
          type="number"
          name="minSize"
          placeholder="Min Size (sqft)"
          min="0"
          value={filters.minSize}
          onChange={handleChange}
        />
        <input
          type="number"
          name="maxSize"
          placeholder="Max Size (sqft)"
          min="0"
          value={filters.maxSize}
          onChange={handleChange}
        />
      </form>
      <div className="property-grid">
        {filtered.length ? (
          filtered.map((p) => <PropertyCard key={p.id} property={p} />)
        ) : (
          <p>No properties found matching your criteria.</p>
        )}
      </div>
    </div>
  );
};

// Property Detail page
const PropertyDetail = ({ properties }) => {
  const { id } = useParams();
  const property = properties.find((p) => p.id === Number(id));

  if (!property) {
    return <p>Property not found.</p>;
  }

  return (
    <div className="property-detail">
      <h1>{property.title}</h1>
      <div className="photos-gallery">
        {property.photos.map((url, i) => (
          <img key={i} src={url} alt={`${property.title} ${i + 1}`} loading="lazy" />
        ))}
      </div>
      <p className="price">${property.price.toLocaleString()}</p>
      <p className="location">{property.location}</p>
      <p className="description">{property.description}</p>
      {property.amenities.length > 0 && (
        <>
          <h3>Amenities</h3>
          <ul className="amenities-list">
            {property.amenities.map((a, i) => (
              <li key={i}>{a}</li>
            ))}
          </ul>
        </>
      )}
      <h3>Location</h3>
      <Map coords={property.coords} />
      <h3>Agent Contact</h3>
      <div className="agent-contact">
        <p>
          <strong>{property.agent.name}</strong>
        </p>
        <p>Phone: {property.agent.phone}</p>
        <p>Email: {property.agent.email}</p>
      </div>
    </div>
  );
};

// Simple Map component using Google Maps iframe
const Map = ({ coords }) => {
  const { lat, lng } = coords;
  const src = `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`;
  return (
    <div className="map-container">
      <iframe
        title="property-location"
        src={src}
        width="100%"
        height="300"
        style={{ border: 0 }}
        allowFullScreen=""
        loading="lazy"
      ></iframe>
    </div>
  );
};

// Login/Signup page
const LoginSignup = ({ onLogin }) => {
  const [isLogin, setIsLogin] = useState(true);
  const [form, setForm] = useState({ username: "", password: "", role: "buyer" });
  const [error, setError] = useState("");
  const navigate = useNavigate();

  const handleChange = (e) => {
    setForm({ ...form, [e.target.name]: e.target.value });
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    setError("");

    if (isLogin) {
      // Login flow
      const user = usersDB.find(
        (u) => u.username === form.username && u.password === form.password
      );
      if (user) {
        onLogin(user);
        navigate("/");
      } else {
        setError("Invalid username or password");
      }
    } else {
      // Signup flow (mock)
      if (
        usersDB.find((u) => u.username === form.username) ||
        !form.username ||
        !form.password
      ) {
        setError("Invalid or existing username");
        return;
      }
      const newUser  = {
        id: usersDB.length + 1,
        username: form.username,
        password: form.password,
        role: form.role,
      };
      usersDB.push(newUser );
      onLogin(newUser );
      navigate("/");
    }
  };

  return (
    <div className="login-signup-page">
      <h1>{isLogin ? "Login" : "Sign Up"}</h1>
      <form className="login-form" onSubmit={handleSubmit}>
        <input
          type="text"
          name="username"
          placeholder="Username"
          value={form.username}
          onChange={handleChange}
          required
        />
        <input
          type="password"
          name="password"
          placeholder="Password"
          value={form.password}
          onChange={handleChange}
          required
        />
        {!isLogin && (
          <select name="role" value={form.role} onChange={handleChange}>
            <option value="buyer">Buyer</option>
            <option value="seller">Seller</option>
            <option value="agent">Agent</option>
          </select>
        )}
        {error && <p className="error-msg">{error}</p>}
        <button type="submit" className="btn-primary">
          {isLogin ? "Login" : "Sign Up"}
        </button>
      </form>
      <p className="toggle-text">
        {isLogin ? "Don't have an account?" : "Already have an account?"}{" "}
        <button className="btn-link" onClick={() => setIsLogin(!isLogin)}>
          {isLogin ? "Sign Up" : "Login"}
        </button>
      </p>
    </div>
  );
};

// Post Property page
const PostProperty = ({ user, onAddProperty }) => {
  const navigate = useNavigate();
  const [form, setForm] = useState({
    title: "",
    price: "",
    location: "",
    type: "apartment",
    size: "",
    description: "",
    amenities: "",
    photos: "",
  });
  const [error, setError] = use

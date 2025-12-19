# Shankar---fashion
import React, { useState, useEffect } from 'react';
import { initializeApp } from 'firebase/app';
import { 
  getAuth, 
  signInAnonymously, 
  signInWithCustomToken, 
  onAuthStateChanged 
} from 'firebase/auth';
import { 
  getFirestore, 
  collection, 
  addDoc, 
  query, 
  onSnapshot, 
  serverTimestamp 
} from 'firebase/firestore';
import { 
  ShoppingBag, Star, Truck, ShieldCheck, 
  Headphones, ArrowRight, Trash2, Plus, Minus, 
  MapPin, Phone, Mail, LayoutDashboard, Instagram, Facebook, Twitter, CheckCircle, X
} from 'lucide-react';

// --- Firebase Configuration ---
const firebaseConfig = JSON.parse(__firebase_config);
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'shankar-fashion-store';

// --- Product Catalog (Mix Items) ---
const PRODUCTS = [
  { id: 1, name: "Premium Men's Watch", price: 1299, category: "Fashion", image: "https://images.unsplash.com/photo-1524592094714-0f0654e20314?auto=format&fit=crop&q=80&w=600", rating: 4.7 },
  { id: 2, name: "Wireless Bluetooth Earbuds", price: 999, category: "Electronics", image: "https://images.unsplash.com/photo-1590658268037-6bf12165a8df?auto=format&fit=crop&q=80&w=600", rating: 4.5 },
  { id: 3, name: "Stylish Cotton Shirt", price: 749, category: "Clothing", image: "https://images.unsplash.com/photo-1596755094514-f87e34085b2c?auto=format&fit=crop&q=80&w=600", rating: 4.4 },
  { id: 4, name: "Smart Fitness Band", price: 1899, category: "Gadgets", image: "https://images.unsplash.com/photo-1575311373937-040b8e1fd5b6?auto=format&fit=crop&q=80&w=600", rating: 4.8 },
  { id: 5, name: "Casual Sneakers", price: 1499, category: "Footwear", image: "https://images.unsplash.com/photo-1542291026-7eec264c27ff?auto=format&fit=crop&q=80&w=600", rating: 4.6 },
  { id: 6, name: "Leather Wallet (Brown)", price: 499, category: "Accessories", image: "https://images.unsplash.com/photo-1627123424574-724758594e93?auto=format&fit=crop&q=80&w=600", rating: 4.2 },
];

const App = () => {
  const [user, setUser] = useState(null);
  const [view, setView] = useState('store'); 
  const [cart, setCart] = useState([]);
  const [isCartOpen, setIsCartOpen] = useState(false);
  const [activeCategory, setActiveCategory] = useState("All");
  const [orders, setOrders] = useState([]);
  const [orderSuccess, setOrderSuccess] = useState(false);
  const [loading, setLoading] = useState(false);

  const [formData, setFormData] = useState({
    name: '', phone: '', address: '', city: '', pincode: ''
  });

  // Contact Info
  const storeContact = {
    name: "शंकर लेटेस्ट फैशन",
    phone: "9536568464",
    email: "manjoo2468@gmail.com"
  };

  // --- Auth & Data Flow ---
  useEffect(() => {
    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (error) {
        console.error("Authentication error:", error);
      }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, setUser);
    return () => unsubscribe();
  }, []);

  useEffect(() => {
    if (!user || view !== 'admin') return;
    const q = query(collection(db, 'artifacts', appId, 'public', 'data', 'orders'));
    const unsubscribe = onSnapshot(q, (snapshot) => {
      const data = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      data.sort((a, b) => (b.date?.seconds || 0) - (a.date?.seconds || 0));
      setOrders(data);
    }, (err) => console.error("Snapshot error:", err));
    return () => unsubscribe();
  }, [user, view]);

  // --- Logic ---
  const addToCart = (product) => {
    setCart(prev => {
      const exist = prev.find(p => p.id === product.id);
      if (exist) return prev.map(p => p.id === product.id ? { ...p, qty: p.qty + 1 } : p);
      return [...prev, { ...product, qty: 1 }];
    });
    setIsCartOpen(true);
  };

  const updateQty = (id, delta) => {
    setCart(prev => prev.map(p => p.id === id ? { ...p, qty: Math.max(1, p.qty + delta) } : p));
  };

  const removeFromCart = (id) => setCart(prev => prev.filter(p => p.id !== id));
  
  const cartTotal = cart.reduce((sum, item) => sum + (item.price * item.qty), 0);

  const handlePlaceOrder = async (e) => {
    e.preventDefault();
    if (!user) return;
    setLoading(true);
    try {
      const orderData = {
        customer: formData,
        items: cart,
        total: cartTotal,
        status: 'नया ऑर्डर',
        date: serverTimestamp(),
        store: storeContact.name,
        userId: user.uid
      };
      await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'orders'), orderData);
      setOrderSuccess(true);
      setCart([]);
      setTimeout(() => { setOrderSuccess(false); setView('store'); }, 4000);
    } catch (err) {
      console.error("Order error:", err);
      alert("ऑर्डर सबमिट करने में समस्या आई।");
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="font-sans text-gray-900 bg-white min-h-screen flex flex-col">
      
      {/* Header */}
      <nav className="sticky top-0 z-50 bg-white border-b px-4 h-16 flex items-center justify-between">
        <div className="flex items-center gap-2 cursor-pointer" onClick={() => setView('store')}>
          <div className="bg-red-600 text-white p-1.5 rounded-lg shadow-md">
            <ShoppingBag size={20} />
          </div>
          <h1 className="text-xl font-bold tracking-tight text-gray-800">
            {storeContact.name}
          </h1>
        </div>

        <div className="flex items-center gap-4">
          <button onClick={() => setView('admin')} className="text-[10px] font-bold text-gray-400 hover:text-red-600 border px-2 py-1 rounded">
            ADMIN
          </button>
          <button className="relative p-2" onClick={() => setIsCartOpen(true)}>
            <ShoppingBag size={24} />
            {cart.length > 0 && (
              <span className="absolute -top-1 -right-1 bg-red-600 text-white text-[10px] w-5 h-5 flex items-center justify-center rounded-full font-bold">
                {cart.reduce((a,b)=>a+b.qty,0)}
              </span>
            )}
          </button>
        </div>
      </nav>

      {view === 'admin' ? (
        /* Admin View */
        <div className="p-4 md:p-8 max-w-6xl mx-auto w-full">
          <div className="flex justify-between items-center mb-6">
            <h2 className="text-2xl font-bold flex items-center gap-2"><LayoutDashboard /> सभी ऑर्डर्स</h2>
            <button onClick={() => setView('store')} className="text-blue-600 font-semibold">स्टोर पर जाएं</button>
          </div>
          <div className="bg-white border rounded-xl overflow-hidden shadow-sm">
            <div className="overflow-x-auto">
              <table className="w-full text-left text-sm">
                <thead className="bg-gray-50 border-b">
                  <tr>
                    <th className="p-4">दिनांक</th>
                    <th className="p-4">ग्राहक</th>
                    <th className="p-4">आइटम</th>
                    <th className="p-4">कुल (₹)</th>
                    <th className="p-4">स्थिति</th>
                  </tr>
                </thead>
                <tbody className="divide-y">
                  {orders.length === 0 ? (
                    <tr><td colSpan="5" className="p-10 text-center text-gray-400">कोई ऑर्डर नहीं मिला।</td></tr>
                  ) : (
                    orders.map(o => (
                      <tr key={o.id} className="hover:bg-gray-50 transition">
                        <td className="p-4 text-xs">{o.date ? new Date(o.date.seconds * 1000).toLocaleString('hi-IN') : 'अभी'}</td>
                        <td className="p-4 font-medium">
                          {o.customer.name}<br/>
                          <span className="text-gray-500 text-xs">{o.customer.phone}</span>
                        </td>
                        <td className="p-4 text-xs">{o.items.map(i => `${i.qty}x ${i.name}`).join(', ')}</td>
                        <td className="p-4 font-bold">₹{o.total}</td>
                        <td className="p-4"><span className="bg-green-100 text-green-700 px-2 py-1 rounded text-[10px] font-bold uppercase">{o.status}</span></td>
                      </tr>
                    ))
                  )}
                </tbody>
              </table>
            </div>
          </div>
        </div>
      ) : view === 'checkout' ? (
        /* Checkout View */
        <div className="max-w-4xl mx-auto p-4 md:py-12 w-full">
          <div className="grid md:grid-cols-2 gap-10">
            <div>
              <h2 className="text-2xl font-bold mb-6">शिपिंग विवरण (Shipping)</h2>
              {orderSuccess ? (
                <div className="bg-green-50 border border-green-200 p-8 rounded-2xl text-center">
                  <CheckCircle size={60} className="text-green-500 mx-auto mb-4" />
                  <h3 className="text-2xl font-bold text-green-800">सफल!</h3>
                  <p className="text-green-600 mt-2">शंकर लेटेस्ट फैशन की ओर से आपको जल्द कॉल आएगा।</p>
                </div>
              ) : (
                <form onSubmit={handlePlaceOrder} className="space-y-4">
                  <input required placeholder="पूरा नाम" className="w-full p-3 border rounded-lg focus:ring-2 focus:ring-red-500 outline-none" value={formData.name} onChange={e=>setFormData({...formData, name:e.target.value})} />
                  <input required placeholder="मोबाइल नंबर" type="tel" className="w-full p-3 border rounded-lg focus:ring-2 focus:ring-red-500 outline-none" value={formData.phone} onChange={e=>setFormData({...formData, phone:e.target.value})} />
                  <textarea required placeholder="पूरा पता (Address)" className="w-full p-3 border rounded-lg focus:ring-2 focus:ring-red-500 outline-none" rows="3" value={formData.address} onChange={e=>setFormData({...formData, address:e.target.value})} />
                  <div className="grid grid-cols-2 gap-4">
                    <input required placeholder="शहर" className="w-full p-3 border rounded-lg focus:ring-2 focus:ring-red-500 outline-none" value={formData.city} onChange={e=>setFormData({...formData, city:e.target.value})} />
                    <input required placeholder="पिन कोड" className="w-full p-3 border rounded-lg focus:ring-2 focus:ring-red-500 outline-none" value={formData.pincode} onChange={e=>setFormData({...formData, pincode:e.target.value})} />
                  </div>
                  <div className="p-4 bg-gray-50 rounded-lg text-sm text-gray-600 border italic">
                    नोट: अभी के लिए यह कैश ऑन डिलीवरी (COD) ऑर्डर है।
                  </div>
                  <button disabled={loading} className="w-full bg-red-600 text-white py-4 rounded-xl font-bold text-lg hover:bg-red-700 transition shadow-lg shadow-red-200 disabled:bg-gray-400">
                    {loading ? "लोडिंग..." : `ऑर्डर पूरा करें - ₹${cartTotal}`}
                  </button>
                </form>
              )}
            </div>
            <div className="bg-gray-50 p-6 rounded-2xl h-fit border">
              <h3 className="font-bold text-lg mb-4">आपका सामान</h3>
              {cart.map(i => (
                <div key={i.id} className="flex justify-between py-2 border-b text-sm">
                  <span>{i.name} (x{i.qty})</span>
                  <span>₹{i.price * i.qty}</span>
                </div>
              ))}
              <div className="flex justify-between font-bold text-xl mt-4">
                <span>कुल:</span>
                <span>₹{cartTotal}</span>
              </div>
            </div>
          </div>
        </div>
      ) : (
        /* Store Front */
        <>
          {/* Hero Section */}
          <header className="relative bg-black text-white py-16 px-4 text-center">
            <div className="absolute inset-0 opacity-40">
              <img src="https://images.unsplash.com/photo-1441986300917-64674bd600d8?auto=format&fit=crop&q=80&w=1200" className="w-full h-full object-cover" alt="Fashion Background" />
            </div>
            <div className="relative z-10">
              <h2 className="text-4xl md:text-5xl font-extrabold mb-4 drop-shadow-lg">लेटेस्ट फैशन का नया ठिकाना</h2>
              <p className="text-gray-200 mb-8 max-w-xl mx-auto uppercase tracking-wide">गैजेट्स, कपड़े और बहुत कुछ। सबसे कम दामों में।</p>
              <a href="#shop" className="bg-red-600 px-10 py-3 rounded-full font-bold hover:bg-red-700 transition shadow-lg inline-block">शॉपिंग शुरू करें</a>
            </div>
          </header>

          {/* Features */}
          <div className="grid grid-cols-1 md:grid-cols-3 gap-4 p-4 border-b bg-gray-50">
            <div className="flex items-center gap-3 p-4 justify-center">
              <Truck className="text-red-600" /> <span className="text-sm font-bold">तेज़ डिलीवरी</span>
            </div>
            <div className="flex items-center gap-3 p-4 justify-center">
              <ShieldCheck className="text-red-600" /> <span className="text-sm font-bold">100% ओरिजिनल</span>
            </div>
            <div className="flex items-center gap-3 p-4 justify-center">
              <Headphones className="text-red-600" /> <span className="text-sm font-bold">सपोर्ट: {storeContact.phone}</span>
            </div>
          </div>

          {/* Products */}
          <section id="shop" className="py-12 container mx-auto px-4 flex-1">
            <h2 className="text-2xl font-bold mb-8 border-l-4 border-red-600 pl-4 uppercase tracking-wider">बेस्ट सेलिंग आइटम्स</h2>
            <div className="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4 md:gap-8">
              {PRODUCTS.map(p => (
                <div key={p.id} className="group border rounded-2xl overflow-hidden hover:shadow-2xl transition-all flex flex-col bg-white">
                  <div className="aspect-[4/5] overflow-hidden bg-gray-100">
                    <img src={p.image} className="w-full h-full object-cover group-hover:scale-110 transition duration-500" alt={p.name} />
                  </div>
                  <div className="p-4 flex flex-col flex-1">
                    <div className="flex justify-between items-center mb-1">
                      <span className="text-[10px] font-bold text-gray-400 uppercase">{p.category}</span>
                      <div className="flex items-center text-yellow-400 text-xs"><Star size={10} fill="currentColor"/> {p.rating}</div>
                    </div>
                    <h3 className="font-bold text-sm md:text-md mb-2 line-clamp-1 group-hover:text-red-600 transition">{p.name}</h3>
                    <div className="mt-auto flex items-center justify-between">
                      <span className="text-lg font-black">₹{p.price}</span>
                      <button onClick={() => addToCart(p)} className="p-2 bg-gray-900 text-white rounded-lg hover:bg-red-600 transition shadow-sm">
                        <Plus size={18} />
                      </button>
                    </div>
                  </div>
                </div>
              ))}
            </div>
          </section>

          {/* Footer */}
          <footer className="bg-gray-900 text-white pt-12 pb-6 px-4">
            <div className="container mx-auto grid md:grid-cols-3 gap-10 border-b border-gray-800 pb-10">
              <div>
                <h3 className="text-xl font-bold mb-4">{storeContact.name}</h3>
                <p className="text-gray-400 text-sm leading-relaxed">हम आपके लिए लेकर आते हैं फैशन और इलेक्ट्रॉनिक्स का बेहतरीन संगम। विश्वास ही हमारी पहचान है।</p>
              </div>
              <div>
                <h4 className="font-bold mb-4 uppercase text-xs tracking-widest text-red-500">संपर्क करें</h4>
                <div className="space-y-3 text-sm text-gray-400">
                  <p className="flex items-center gap-2 hover:text-white transition cursor-pointer"><Phone size={16}/> {storeContact.phone}</p>
                  <p className="flex items-center gap-2 hover:text-white transition cursor-pointer"><Mail size={16}/> {storeContact.email}</p>
                  <p className="flex items-center gap-2 hover:text-white transition cursor-pointer"><MapPin size={16}/> भारत (Online Store)</p>
                </div>
              </div>
              <div>
                <h4 className="font-bold mb-4 uppercase text-xs tracking-widest text-red-500">Follow Us</h4>
                <div className="flex gap-4">
                  <Instagram className="hover:text-red-500 cursor-pointer transition" />
                  <Facebook className="hover:text-blue-500 cursor-pointer transition" />
                  <Twitter className="hover:text-blue-400 cursor-pointer transition" />
                </div>
              </div>
            </div>
            <p className="text-center text-gray-500 text-[10px] mt-8 uppercase tracking-widest">&copy; 2024 {storeContact.name}. All rights reserved.</p>
          </footer>
        </>
      )}

      {/* Cart Drawer */}
      {isCartOpen && (
        <div className="fixed inset-0 z-[60] flex justify-end">
          <div className="absolute inset-0 bg-black/60 backdrop-blur-sm" onClick={() => setIsCartOpen(false)} />
          <div className="relative bg-white w-full max-w-sm h-full flex flex-col shadow-2xl animate-in slide-in-from-right duration-300">
            <div className="p-4 border-b flex justify-between items-center bg-gray-50">
              <h2 className="font-bold text-lg">शॉपिंग कार्ट ({cart.length})</h2>
              <button onClick={() => setIsCartOpen(false)} className="hover:rotate-90 transition duration-200"><X size={24}/></button>
            </div>
            <div className="flex-1 overflow-y-auto p-4 space-y-4 bg-gray-50/30">
              {cart.length === 0 ? (
                <div className="flex flex-col items-center justify-center h-full text-gray-400 space-y-3">
                   <ShoppingBag size={48} className="opacity-20" />
                   <p>कार्ट अभी खाली है</p>
                </div>
              ) : (
                cart.map(item => (
                  <div key={item.id} className="flex gap-4 border rounded-xl p-3 bg-white shadow-sm hover:shadow-md transition">
                    <img src={item.image} className="w-16 h-16 object-cover rounded-md" alt={item.name} />
                    <div className="flex-1 min-w-0">
                      <h4 className="font-bold text-sm truncate">{item.name}</h4>
                      <p className="text-red-600 font-bold text-sm">₹{item.price}</p>
                      <div className="flex items-center gap-3 mt-2 bg-gray-50 w-fit rounded-lg px-2 border">
                        <button onClick={()=>updateQty(item.id, -1)} className="p-1 hover:text-red-500"><Minus size={12}/></button>
                        <span className="text-xs font-bold w-4 text-center">{item.qty}</span>
                        <button onClick={()=>updateQty(item.id, 1)} className="p-1 hover:text-red-500"><Plus size={12}/></button>
                      </div>
                    </div>
                    <button onClick={()=>removeFromCart(item.id)} className="text-gray-300 hover:text-red-500 self-start transition"><Trash2 size={18}/></button>
                  </div>
                ))
              )}
            </div>
            {cart.length > 0 && (
              <div className="p-4 border-t bg-white shadow-[0_-4px_10px_rgba(0,0,0,0.05)]">
                <div className="flex justify-between font-black text-xl mb-4">
                  <span>Total</span>
                  <span className="text-red-600">₹{cartTotal}</span>
                </div>
                <button onClick={()=>{setIsCartOpen(false); setView('checkout');}} className="w-full bg-red-600 text-white py-4 rounded-xl font-bold text-lg hover:bg-red-700 transition shadow-lg shadow-red-200 uppercase tracking-wide">
                  चेकआउट करें
                </button>
              </div>
            )}
          </div>
        </div>
      )}

    </div>
  );
};

export default App;

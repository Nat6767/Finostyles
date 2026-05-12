export default function FinoStylePreview() {
  const pages = [
    'Home',
    'About Us',
    'Services',
    'Gallery',
    'Bridal Beauty',
    'Reviews',
    'Booking',
    'Contact'
  ];

  const services = [
    'Hair Styling',
    'Hair Coloring',
    'Braiding',
    'Makeup',
    'Eyebrow Services',
    'Hair Treatments',
    'Extensions',
    'Bridal Beauty'
  ];

  return (
    <div className="min-h-screen bg-[#050505] text-white font-sans">
      {/* Header */}
      <header className="fixed top-0 left-0 right-0 z-50 backdrop-blur-xl bg-black/50 border-b border-[#c5a46d]/20">
        <div className="max-w-7xl mx-auto px-6 py-5 flex items-center justify-between">
          <h1 className="text-3xl font-serif tracking-wide text-[#c5a46d]">
            Fino Style
          </h1>

          <nav className="hidden md:flex gap-8 text-sm font-medium text-white">
            {pages.map((page) => (
              <a
                key={page}
                href="#"
                className="hover:text-[#c5a46d] transition"
              >
                {page}
              </a>
            ))}
          </nav>

          <button className="bg-[#c5a46d] text-white px-5 py-2 rounded-full shadow-lg hover:scale-105 transition">
            Book Now
          </button>
        </div>
      </header>

      {/* Hero */}
      <section
        className="h-screen bg-cover bg-center relative flex items-center justify-center text-center"
        style={{
          backgroundImage:
            "url('sandbox:/mnt/data/F2FB8FCA-067B-4B95-B6C4-0AEFE1D2362E.jpeg')"
        }}
      >
        <div className="absolute inset-0 bg-black/55"></div>

        <div className="relative z-10 px-6 max-w-4xl text-white">
          <p className="uppercase tracking-[0.4em] text-sm mb-5 text-[#e6d2ab]">
            Luxury Beauty Salon • Garland, Texas
          </p>

          <h2 className="text-5xl md:text-7xl font-serif leading-tight mb-8">
            Luxury Beauty & Hair Experience in Garland
          </h2>

          <p className="text-lg text-gray-200 leading-8 mb-10 max-w-2xl mx-auto">
            Modern minimalist luxury salon offering premium hair styling,
            coloring, bridal beauty, extensions, makeup artistry, and more.
          </p>

          <div className="flex flex-wrap justify-center gap-5">
            <button className="bg-[#c5a46d] px-8 py-4 rounded-full font-semibold hover:scale-105 transition shadow-2xl">
              Book Appointment
            </button>

            <button className="border border-white px-8 py-4 rounded-full hover:bg-[#111111] hover:text-black transition">
              View Services
            </button>
          </div>
        </div>
      </section>

      {/* About */}
      <section className="py-28 px-6">
        <div className="max-w-7xl mx-auto grid lg:grid-cols-2 gap-16 items-center">
          <div>
            <p className="text-[#c5a46d] uppercase tracking-[0.3em] text-sm mb-4">
              About Fino Style
            </p>

            <h3 className="text-5xl font-serif mb-8 leading-tight">
              Modern Luxury Beauty Designed Around You
            </h3>

            <p className="text-gray-300 leading-8 mb-6 text-lg">
              Fino Style delivers a luxury beauty experience with elegant
              service, personalized care, and a welcoming atmosphere that makes
              every guest feel confident and beautiful.
            </p>

            <p className="text-gray-300 leading-8 mb-10 text-lg">
              Our salon combines modern minimalist aesthetics with premium
              beauty artistry to create unforgettable hair and beauty
              transformations.
            </p>

            <div className="grid grid-cols-3 gap-5">
              <div className="bg-[#111111] rounded-3xl shadow-xl p-6 text-center">
                <h4 className="text-4xl text-[#c5a46d] font-serif">10+</h4>
                <p className="text-gray-400 mt-2">Years</p>
              </div>

              <div className="bg-[#111111] rounded-3xl shadow-xl p-6 text-center">
                <h4 className="text-4xl text-[#c5a46d] font-serif">500+</h4>
                <p className="text-gray-400 mt-2">Clients</p>
              </div>

              <div className="bg-[#111111] rounded-3xl shadow-xl p-6 text-center">
                <h4 className="text-4xl text-[#c5a46d] font-serif">5.0</h4>
                <p className="text-gray-400 mt-2">Rating</p>
              </div>
            </div>
          </div>

          <div>
            <img
              src="sandbox:/mnt/data/48ADDD37-65B3-4BF1-A72B-DE9266148F28.jpeg"
              alt="Salon"
              className="rounded-[2rem] shadow-2xl"
            />
          </div>
        </div>
      </section>

      {/* Services */}
      <section className="py-28 px-6 bg-[#111111]">
        <div className="max-w-7xl mx-auto">
          <div className="text-center mb-20">
            <p className="text-[#c5a46d] uppercase tracking-[0.3em] text-sm mb-4">
              Luxury Services
            </p>

            <h3 className="text-5xl font-serif mb-6">
              Premium Beauty Experiences
            </h3>
          </div>

          <div className="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            {services.map((service) => (
              <div
                key={service}
                className="bg-[#161616] border border-[#c5a46d]/10 p-8 rounded-[2rem] shadow-lg hover:-translate-y-3 transition duration-300"
              >
                <div className="w-16 h-16 rounded-full bg-[#c5a46d]/20 flex items-center justify-center mb-6">
                  ✨
                </div>

                <h4 className="text-2xl font-serif mb-4">{service}</h4>

                <p className="text-gray-300 leading-7">
                  Elegant, personalized beauty services tailored for luxury,
                  confidence, and modern style.
                </p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Gallery */}
      <section className="py-28 px-6">
        <div className="max-w-7xl mx-auto">
          <div className="text-center mb-20">
            <p className="text-[#c5a46d] uppercase tracking-[0.3em] text-sm mb-4">
              Gallery
            </p>

            <h3 className="text-5xl font-serif mb-6">
              Luxury Salon Aesthetic
            </h3>
          </div>

          <div className="grid md:grid-cols-3 gap-6">
            {[
              'sandbox:/mnt/data/6B751143-4E7D-4F3A-867A-7FC17BD92A03.jpeg',
              'sandbox:/mnt/data/BFE40034-B1D5-4B15-91E1-D31318FC7F5C.jpeg',
              'sandbox:/mnt/data/3403CBD9-83B6-4251-822E-CD1B69D16146.jpeg'
            ].map((img, i) => (
              <div
                key={i}
                className="overflow-hidden rounded-[2rem] shadow-2xl"
              >
                <img
                  src={img}
                  alt="Gallery"
                  className="h-[420px] w-full object-cover hover:scale-110 transition duration-700"
                />
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Reviews */}
      <section className="py-28 px-6 bg-[#080808] text-white">
        <div className="max-w-7xl mx-auto text-center">
          <h3 className="text-6xl font-serif text-[#c5a46d] mb-4">5.0 ★</h3>

          <p className="text-gray-300 mb-16 text-lg">
            Loved by clients across Garland, Texas.
          </p>

          <div className="grid md:grid-cols-3 gap-8">
            {[
              'Beautiful place and excellent service!',
              'Professional, attentive, and incredibly skilled.',
              'Can’t wait to see the new location.'
            ].map((review, i) => (
              <div
                key={i}
                className="bg-[#111111]/5 border border-white/10 backdrop-blur-xl p-10 rounded-[2rem] hover:-translate-y-3 transition"
              >
                <div className="text-[#c5a46d] text-2xl mb-5">★★★★★</div>
                <p className="text-gray-300 leading-8 text-lg">“{review}”</p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Booking */}
      <section className="py-28 px-6 bg-[#111111]">
        <div className="max-w-4xl mx-auto bg-[#111111] border border-[#c5a46d]/10 rounded-[2rem] shadow-2xl p-10 md:p-16">
          <div className="text-center mb-12">
            <h3 className="text-5xl font-serif mb-4">
              Book Your Appointment
            </h3>

            <p className="text-gray-300 text-lg">
              Reserve your luxury beauty experience today.
            </p>
          </div>

          <div className="grid md:grid-cols-2 gap-6">
            <input
              placeholder="Full Name"
              className="p-4 rounded-2xl border border-[#c5a46d]/20 bg-[#1a1a1a] text-white"
            />

            <input
              placeholder="Phone Number"
              className="p-4 rounded-2xl border border-[#c5a46d]/20 bg-[#1a1a1a] text-white"
            />

            <input
              placeholder="Email Address"
              className="p-4 rounded-2xl border border-[#c5a46d]/20 bg-[#1a1a1a] text-white"
            />

            <select className="p-4 rounded-2xl border border-[#c5a46d]/20 bg-[#1a1a1a] text-white">
              <option>Select Service</option>
              <option>Hair Styling</option>
              <option>Makeup</option>
              <option>Bridal Beauty</option>
            </select>
          </div>

          <textarea
            placeholder="Tell us about your appointment needs..."
            className="mt-6 w-full p-4 rounded-2xl border border-[#c5a46d]/20 bg-[#1a1a1a] text-white h-40"
          />

          <button className="mt-8 bg-[#c5a46d] text-white px-8 py-4 rounded-full shadow-xl hover:scale-105 transition">
            Submit Appointment Request
          </button>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-[#020202] text-white px-6 py-16">
        <div className="max-w-7xl mx-auto grid md:grid-cols-4 gap-10">
          <div>
            <h4 className="text-3xl font-serif text-[#c5a46d] mb-4">
              Fino Style
            </h4>

            <p className="text-gray-400 leading-7">
              Luxury beauty salon experience in Garland, Texas.
            </p>
          </div>

          <div>
            <h5 className="text-xl mb-5 font-semibold">Quick Links</h5>
            <div className="space-y-3 text-gray-400">
              <p>About Us</p>
              <p>Services</p>
              <p>Gallery</p>
              <p>Booking</p>
            </div>
          </div>

          <div>
            <h5 className="text-xl mb-5 font-semibold">Contact</h5>
            <div className="space-y-3 text-gray-400">
              <p>4413 W Walnut St Unit 423</p>
              <p>Garland, TX 75042</p>
              <p>(469) 627-3782</p>
            </div>
          </div>

          <div>
            <h5 className="text-xl mb-5 font-semibold">Follow Us</h5>
            <div className="flex gap-4 text-2xl text-[#c5a46d]">
              <span>◎</span>
              <span>◉</span>
              <span>◌</span>
            </div>
          </div>
        </div>

        <div className="border-t border-white/10 mt-16 pt-8 text-center text-gray-400">
          © 2026 Fino Style. All Rights Reserved.
        </div>
      </footer>
    </div>
  );
}

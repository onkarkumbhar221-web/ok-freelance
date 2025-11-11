import React from 'react'

export default function PortfolioSite() {
  return (
    <div className="min-h-screen bg-gray-50 text-gray-800 font-sans p-6">
      <header className="max-w-5xl mx-auto flex items-center justify-between py-6">
        <div>
          <h1 className="text-2xl font-bold">Onkar Kumbhar</h1>
          <p className="text-sm text-gray-600">Video & Voice Editor | Excel, Data Entry & Translation Expert</p>
        </div>
        <nav className="space-x-4 text-sm">
          <a href="#about" className="hover:underline">About</a>
          <a href="#services" className="hover:underline">Services</a>
          <a href="#portfolio" className="hover:underline">Portfolio</a>
          <a href="#contact" className="hover:underline">Contact</a>
        </nav>
      </header>

      <main className="max-w-5xl mx-auto">
        {/* Hero */}
        <section className="bg-white rounded-2xl p-8 shadow mb-8 grid md:grid-cols-2 gap-6 items-center">
          <div>
            <h2 className="text-3xl font-extrabold mb-3">Creative freelancer for video, data & translation</h2>
            <p className="text-gray-600 mb-4">I help creators and businesses with video editing, clean Excel reports, fast data entry & accurate English/Hindi/Marathi translation with voiceovers.</p>
            <div className="flex gap-3">
              <a href="#contact" className="inline-block bg-blue-600 text-white px-5 py-2 rounded-lg">Hire me</a>
              <a href="#portfolio" className="inline-block border border-gray-300 px-5 py-2 rounded-lg">View portfolio</a>
            </div>
          </div>
          <div className="flex justify-center">
            <div className="w-64 h-64 bg-gradient-to-br from-blue-100 to-purple-100 rounded-lg flex items-center justify-center">
              <div className="text-center">
                <p className="text-sm text-gray-500">Profile image</p>
                <div className="w-24 h-24 bg-white rounded-full mx-auto mt-3 shadow" />
              </div>
            </div>
          </div>
        </section>

        {/* About */}
        <section id="about" className="mb-8">
          <div className="bg-white p-6 rounded-2xl shadow">
            <h3 className="text-xl font-semibold mb-3">About Me</h3>
            <p className="text-gray-600">Hi — I’m Onkar. I provide video editing, Excel reporting, data entry & cleaning, translation (English/Hindi/Marathi), and voiceover services. I focus on accuracy, fast delivery, and clear communication. Below are samples you can preview or download.</p>
          </div>
        </section>

        {/* Services */}
        <section id="services" className="mb-8 grid sm:grid-cols-2 gap-4">
          <ServiceCard title="Video Editing" bullets={["YouTube & short-form edits","Color correction & audio mixing","Subtitles & captions"]} />
          <ServiceCard title="Excel & Data" bullets={["Data entry & cleaning","Dashboards & Pivot Tables","Automation (formulas)"]} />
          <ServiceCard title="Translation" bullets={["English ↔ Hindi ↔ Marathi","Tone-preserving translation","Transcription & subtitling"]} />
          <ServiceCard title="Voiceover" bullets={["Studio-quality recordings","Clean editing & delivery","Multiple language narration"]} />
        </section>

        {/* Portfolio */}
        <section id="portfolio" className="mb-8">
          <h3 className="text-xl font-semibold mb-4">Portfolio — Selected Projects</h3>
          <div className="grid md:grid-cols-3 gap-4">
            <PortfolioCard
              title="YouTube Short Edit"
              description="Short-form video edit with transitions, subtitles, and music sync."
              thumbnailAlt="Video thumbnail"
            />

            <PortfolioCard
              title="Sales Dashboard (Excel)"
              description="Interactive dashboard with Pivot Tables, charts, and slicers for quick insights."
              thumbnailAlt="Dashboard preview"
            />

            <PortfolioCard
              title="Translation + Voiceover"
              description="English to Hindi and Marathi translation with recorded voice narration samples."
              thumbnailAlt="Translation preview"
            />

            <PortfolioCard
              title="Data Cleaning Sample"
              description="Before/after dataset cleanup: removed duplicates, normalized formats, and automated totals."
              thumbnailAlt="Data cleanup preview"
            />

            <PortfolioCard
              title="Expense Tracker (Excel)"
              description="Automated expense tracker with monthly summary and charts."
              thumbnailAlt="Expense tracker preview"
            />

            <PortfolioCard
              title="Voice Demo Pack"
              description="Short voiceover samples in English and Hindi — clear, neutral accent."
              thumbnailAlt="Voice demo preview"
            />
          </div>
        </section>

        {/* Testimonials */}
        <section className="mb-8">
          <div className="bg-white p-6 rounded-2xl shadow">
            <h3 className="text-xl font-semibold mb-3">Testimonials</h3>
            <blockquote className="text-gray-600 italic">"Fast, accurate, and great communication — delivered above expectations." — Sample Client</blockquote>
          </div>
        </section>

        {/* Contact */}
        <section id="contact" className="mb-12">
          <div className="bg-white p-6 rounded-2xl shadow">
            <h3 className="text-xl font-semibold mb-3">Contact</h3>
            <p className="text-gray-600 mb-4">Ready to start your project? Send me a message and I’ll reply quickly.</p>
            <ContactForm />
          </div>
        </section>
      </main>

      <footer className="max-w-5xl mx-auto text-center py-6 text-sm text-gray-500">
        © {new Date().getFullYear()} Onkar Kumbhar — Video Editing · Excel · Translation · Voiceover
      </footer>
    </div>
  )
}

function ServiceCard({ title, bullets }) {
  return (
    <div className="bg-white p-5 rounded-2xl shadow">
      <h4 className="font-semibold mb-2">{title}</h4>
      <ul className="text-sm text-gray-600 space-y-1">
        {bullets.map((b, i) => (
          <li key={i}>• {b}</li>
        ))}
      </ul>
    </div>
  )
}

function PortfolioCard({ title, description, thumbnailAlt }) {
  return (
    <div className="bg-white rounded-2xl shadow p-4 flex flex-col">
      <div className="h-36 bg-gray-100 rounded-lg mb-3 flex items-center justify-center">
        <span className="text-gray-400">{thumbnailAlt}</span>
      </div>
      <h5 className="font-medium">{title}</h5>
      <p className="text-sm text-gray-600 flex-1">{description}</p>
      <div className="mt-3 flex gap-2">
        <button className="flex-1 border border-gray-300 px-3 py-2 rounded-lg text-sm">Preview</button>
        <a className="flex-1 bg-blue-600 text-white px-3 py-2 rounded-lg text-sm text-center" href="#contact">Hire</a>
      </div>
    </div>
  )
}

function ContactForm() {
  function handleSubmit(e) {
    e.preventDefault()
    alert('Thank you! This demo form does not send messages — integrate a backend or a service like Formspree to receive submissions.')
  }

  return (
    <form onSubmit={handleSubmit} className="grid md:grid-cols-2 gap-4">
      <input required placeholder="Your name" className="p-3 border rounded-lg" />
      <input required placeholder="Your email" type="email" className="p-3 border rounded-lg" />
      <input placeholder="Project budget (optional)" className="p-3 border rounded-lg" />
      <select className="p-3 border rounded-lg">
        <option>Service needed</option>
        <option>Video Editing</option>
        <option>Excel / Data</option>
        <option>Translation / Voiceover</option>
      </select>
      <textarea required placeholder="Project details" className="p-3 border rounded-lg md:col-span-2" rows={4} />
      <div className="md:col-span-2 flex gap-3">
        <button type="submit" className="bg-green-600 text-white px-5 py-2 rounded-lg">Send message</button>
        <a href="mailto:youremail@example.com" className="px-5 py-2 border rounded-lg">Email me</a>
      </div>
    </form>
  )
}

// Opens a static page with same size as main window
    private static void showStaticPage(String title) {
        JFrame staticFrame = new JFrame(title);
        staticFrame.setSize(1100, 680);
        staticFrame.setLocationRelativeTo(mainFrame);
        
        // -- NEWLY ADDED --
        JPanel panel = new JPanel(new BorderLayout());
        panel.setBackground(Color.WHITE);

        // Header
        JPanel headerPanel = new JPanel(new BorderLayout());
        headerPanel.setBackground(new Color(0, 204, 255)); // cyan
        JLabel lbl = new JLabel("OPPA AIRLINES", SwingConstants.CENTER);
        lbl.setFont(new Font("Arial BLACK", Font.BOLD, 34));
        lbl.setForeground(Color.BLACK);
        headerPanel.add(lbl, BorderLayout.CENTER);
        panel.add(headerPanel, BorderLayout.NORTH);
        
        JTextArea content = new JTextArea();
        content.setFont(new Font("Serif", Font.PLAIN, 18));
        content.setEditable(false);
        content.setWrapStyleWord(true);
        content.setLineWrap(true);

     // Different content for ABOUT US, CONTACT US, etc.
        switch (title) {
            case "ABOUT US" -> content.setText(
                "At Oppa AirLines, we believe that traveling should be more than just reaching a destination, " +
                "it should be a seamless, stress-free experience. Our mission is to make every journey simple, " +
                "convenient, and enjoyable by offering reliable flights, easy booking options, and exceptional " +
                "customer care. Whether you're flying for business or leisure, we are committed to connecting you " +
                "to the world with comfort and efficiency. With a focus on safety, innovation, and hospitality, " +
                "we strive to give our passengers peace of mind and the confidence to travel with ease."
            );
            case "CONTACT US" -> content.setText(
                "✈️ Oppa Airlines - Contact Information\n\n" +
                "📍 Office Location\n" +
                "   Bangkal, Davao City, Philippines\n\n" +
                "📞 Phone Numbers\n" +
                "   Landline: (082) 234-5678\n" +
                "   Mobile: 0917-987-6543\n\n" +
                "✉️ Email Address\n" +
                "   oppairlines.ph@gmail.com\n\n" +
                "🕐 Office Hours\n" +
                "   Monday - Friday: 8:30 AM - 6:00 PM\n" +
                "   Saturday: 9:00 AM - 3:00 PM\n" +
                "   Sunday: Closed\n\n" +
                "📱 Social Media\n" +
                "   Facebook: fb.com/OppaAirlinesPH\n" +
                "   Instagram: @OppaAirlines"
            );
            case "PROMO" -> content.setText(
                "🇨🇦 Canada - Up to 30% OFF on round-trip fares\n\n" +
                "🇺🇸 USA - Save ₱5,000 on select flights\n\n" +
                "🇸🇬 Singapore - Special fare starts at ₱6,999\n\n" +
                "🇯🇵 Japan - Buy 1, Get 1 Half Off (limited seats only!)\n\n" +
                "🇹🇭 Thailand - Round-trip fare as low as ₱8,499\n\n" +
                "🇰🇷 Korea - FREE 20kg baggage allowance included\n\n" +
                "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\n\n" +
                "📅 Booking Period: September - December\n" +
                "✈️ Travel Period: Until March next year\n" +
                "📍 Visit us at Bangkal, Davao City\n" +
                "📞 (082) 234-5678 | 📱 0917-987-6543\n" +
                "✉️ oppairlines.ph@gmail.com\n" +
                "📱 Follow us: fb.com/OppaAirlinesPH | @OppaAirlines\n" +
                "✈️ Book early, travel happy - only with Oppa Airlines!"
            );
            case "NEED HELP?" -> content.setText(
                "We're here to make your journey as smooth as possible. If you're experiencing issues with booking, " +
                "payments, cancellations, or flight updates, check our quick guides and FAQs for instant solutions. " +
                "Still stuck? Our support team is just a click or call away—ready to assist you 24/7.\n\n" +
                "📞 Phone Numbers\n" +
                "   Landline: (082) 234-5678\n" +
                "   Mobile: 0917-987-6543\n\n" +
                "✉️ Email Address\n" +
                "   oppairlines.ph@gmail.com"
            );
            default -> content.setText("Write your " + title + " content here...");
        }

        // ===== PLACEHOLDER CONTENT =====
        JPanel contentPanel = new JPanel(new BorderLayout());
        contentPanel.setBackground(new Color(230, 230, 230));
        content.setBackground(new Color(230, 230, 230));
        contentPanel.setBorder(BorderFactory.createEmptyBorder(30, 40, 30, 40));
        contentPanel.add(content, BorderLayout.CENTER);

        panel.add(contentPanel, BorderLayout.CENTER);


        // Back button
        JButton backBtn = new JButton("BACK");
        backBtn.setBackground(new Color(0, 153, 204));
        backBtn.setForeground(Color.BLACK);
        backBtn.setFont(new Font("Arial", Font.BOLD, 12));
        backBtn.setPreferredSize(new Dimension(100, 35));
        backBtn.addActionListener(e -> staticFrame.dispose());
        
        JPanel bottom = new JPanel(new FlowLayout(FlowLayout.RIGHT, 20, 10));
        bottom.setBackground(Color.WHITE);
        bottom.add(backBtn);

        panel.add(bottom, BorderLayout.SOUTH);

        staticFrame.add(panel);
        staticFrame.setVisible(true);
    }
}

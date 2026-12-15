#quantnexs-campus-connect-tracker

void main() {
  runApp(const QuantNexsTrackerApp());
}

class QuantNexsTrackerApp extends StatelessWidget {
  const QuantNexsTrackerApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'QuantNexs Campus Connect',
      theme: ThemeData(
        scaffoldBackgroundColor: const Color(0xFF0A192F), // Brand Navy
        colorScheme: ColorScheme.dark(
          primary: const Color(0xFF00BFA5), // Brand Teal
          secondary: const Color(0xFF76FF03), // Brand Lime Green
        ),
        useMaterial3: true,
      ),
      home: const CampusTrackerScreen(),
    );
  }
}

class CollegeLead {
  final String name;
  final String city;
  final String dept;
  String status;

  CollegeLead({
    required this.name,
    required this.city,
    required this.dept,
    this.status = 'Contacted',
  });
}

class CampusTrackerScreen extends StatefulWidget {
  const CampusTrackerScreen({super.key});

  @override
  State<CampusTrackerScreen> createState() => _CampusTrackerScreenState();
}

class _CampusTrackerScreenState extends State<CampusTrackerScreen> {
  final List<String> statuses = ['Contacted', 'Replied', 'Meeting', 'MoU'];
  String selectedFilter = 'All';

  final List<CollegeLead> leads = [
    CollegeLead(name: 'Medi-Caps University', city: 'Indore', dept: 'CSE, AI & ML, DS', status: 'Meeting'),
    CollegeLead(name: 'Acropolis Institute (AITR)', city: 'Indore', dept: 'CSE, AI & ML', status: 'Replied'),
    CollegeLead(name: 'SGSITS', city: 'Indore', dept: 'CSE, IT', status: 'Contacted'),
    CollegeLead(name: 'IET-DAVV', city: 'Indore', dept: 'CSE, IT', status: 'Contacted'),
    CollegeLead(name: 'IPS Academy', city: 'Indore', dept: 'CSE, AI & DS', status: 'Replied'),
    CollegeLead(name: 'PIEMR', city: 'Indore', dept: 'CSE, AI & DS', status: 'Meeting'),
    CollegeLead(name: 'Symbiosis (SUAS)', city: 'Indore', dept: 'CSIT, AI & DS', status: 'MoU'),
    CollegeLead(name: 'SAGE University', city: 'Indore', dept: 'CSE, AI, DS', status: 'MoU'),
    CollegeLead(name: 'LNCT Bhopal', city: 'Bhopal', dept: 'CSE, AI & ML', status: 'Meeting'),
    CollegeLead(name: 'Oriental Institute (OIST)', city: 'Bhopal', dept: 'CSE, AI & DS', status: 'Replied'),
    CollegeLead(name: 'TIT Bhopal', city: 'Bhopal', dept: 'CSE, AI & ML', status: 'Contacted'),
    CollegeLead(name: 'SIRT Bhopal', city: 'Bhopal', dept: 'CSE, AI & DS', status: 'Contacted'),
    CollegeLead(name: 'VIT Bhopal University', city: 'Bhopal', dept: 'CSE, AI & ML', status: 'Replied'),
    CollegeLead(name: 'Jagran Lakecity University', city: 'Bhopal', dept: 'CSE, AI & DS', status: 'Contacted'),
    CollegeLead(name: 'MANIT Bhopal', city: 'Bhopal', dept: 'CSE, Data Science', status: 'Contacted'),
  ];

  Color _statusColor(String status) {
    switch (status) {
      case 'MoU':
        return const Color(0xFF76FF03); // Lime Green
      case 'Meeting':
        return const Color(0xFF00BFA5); // Teal
      case 'Replied':
        return Colors.amberAccent;
      default:
        return Colors.lightBlueAccent;
    }
  }

  @override
  Widget build(BuildContext context) {
    final filteredLeads = selectedFilter == 'All'
        ? leads
        : leads.where((c) => c.status == selectedFilter).toList();

    int countByStatus(String s) => leads.where((c) => c.status == s).length;

    return Scaffold(
      appBar: AppBar(
        backgroundColor: const Color(0xFF112240),
        title: const Text(
          'QuantNexs Campus Connect',
          style: TextStyle(fontWeight: FontWeight.bold, color: Colors.white),
        ),
        centerTitle: false,
      ),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          children: [
            // Summary Cards Row
            Row(
              mainAxisAlignment: MainAxisAlignment.spaceBetween,
              children: [
                _statCard('Total', leads.length.toString(), Colors.white),
                _statCard('Replied', countByStatus('Replied').toString(), Colors.amberAccent),
                _statCard('Meetings', countByStatus('Meeting').toString(), const Color(0xFF00BFA5)),
                _statCard('MoUs', countByStatus('MoU').toString(), const Color(0xFF76FF03)),
              ],
            ),
            const SizedBox(height: 14),
            // Filter Chips
            SingleChildScrollView(
              scrollDirection: Axis.horizontal,
              child: Row(
                children: ['All', ...statuses].map((filter) {
                  final isSelected = selectedFilter == filter;
                  return Padding(
                    padding: const EdgeInsets.only(right: 8.0),
                    child: ChoiceChip(
                      label: Text(filter),
                      selected: isSelected,
                      selectedColor: const Color(0xFF00BFA5),
                      backgroundColor: const Color(0xFF112240),
                      labelStyle: TextStyle(
                        color: isSelected ? Colors.black : Colors.white70,
                        fontWeight: FontWeight.bold,
                      ),
                      onSelected: (_) => setState(() => selectedFilter = filter),
                    ),
                  );
                }).toList(),
              ),
            ),
            const SizedBox(height: 12),
            // College Pipeline List
            Expanded(
              child: ListView.builder(
                itemCount: filteredLeads.length,
                itemBuilder: (context, index) {
                  final college = filteredLeads[index];
                  return Card(
                    color: const Color(0xFF112240),
                    margin: const EdgeInsets.only(bottom: 10),
                    shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
                    child: ListTile(
                      title: Text(
                        college.name,
                        style: const TextStyle(fontWeight: FontWeight.bold, color: Colors.white),
                      ),
                      subtitle: Text(
                        '${college.city} • ${college.dept}',
                        style: const TextStyle(color: Colors.white60, fontSize: 12),
                      ),
                      trailing: DropdownButton<String>(
                        value: college.status,
                        dropdownColor: const Color(0xFF112240),
                        underline: const SizedBox(),
                        style: TextStyle(
                          color: _statusColor(college.status),
                          fontWeight: FontWeight.bold,
                        ),
                        items: statuses.map((String s) {
                          return DropdownMenuItem<String>(
                            value: s,
                            child: Text(s, style: TextStyle(color: _statusColor(s))),
                          );
                        }).toList(),
                        onChanged: (newVal) {
                          if (newVal != null) {
                            setState(() => college.status = newVal);
                          }
                        },
                      ),
                    ),
                  );
                },
              ),
            ),
          ],
        ),
      ),
    );
  }

  Widget _statCard(String label, String count, Color color) {
    return Expanded(
      child: Container(
        margin: const EdgeInsets.symmetric(horizontal: 4),
        padding: const EdgeInsets.symmetric(vertical: 12),
        decoration: BoxDecoration(
          color: const Color(0xFF112240),
          borderRadius: BorderRadius.circular(10),
          border: Border.all(color: color.withOpacity(0.4)),
        ),
        child: Column(
          children: [
            Text(count, style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold, color: color)),
            const SizedBox(height: 2),
            Text(label, style: const TextStyle(fontSize: 11, color: Colors.white70)),
          ],
        ),
      ),
    );
  }
}


